<img src="Assets/app_64.png" alt="Network IP to Port Tracer" width="64">

# Network IP to Port Tracer

[![Version](https://img.shields.io/badge/version-2.3.0-0078D4.svg)](CHANGELOG.md)
[![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-555555.svg)](#download)
[![Runtime](https://img.shields.io/badge/.NET-8.0%20self--contained-512BD4.svg)](#system-requirements)
[![License](https://img.shields.io/badge/license-Freeware%20EULA-brightgreen.svg)](EULA.txt)
[![Developer](https://img.shields.io/badge/developer-Yash%20Nalawde-blue.svg)](#author)

---

Find the exact switch port behind an IP or MAC address. Give the app a seed switch, a list of targets and read-only CLI credentials; it resolves each address through ARP, follows the MAC address table across CDP and LLDP uplinks, and stops at the **access port, VLAN, port description and connected endpoint**, with a hop-by-hop timeline and a CSV you can hand to the field team.

[Download](#download) · [First trace](#quick-start) · [Feature guide](#feature-guide) · [How a trace works](#how-a-trace-works) · [Results](#results) · [Credentials](#credentials) · [Updates](#updates) · [FAQ](#faq) · [Support](#support)

![Port Tracer workspace in dark mode with the target list and seed switch on the left and three traced endpoints in the results table](Assets/screenshots/tracer-dark.png)

*The **Port Tracer** workspace in v2.3.0 with synthetic results. Two endpoints resolved to `Gi1/0/18` and `Gi1/0/22` on an access switch two hops from the seed; the third address had no ARP entry and is reported as a failure instead of a guess.*

<a id="whats-new-in-v230"></a>

> [!NOTE]
> **What's New in v2.3.0**
> - **New cross-platform desktop app**: one interface for Windows, macOS and Linux with Dark, Light and Follow System themes, automatic high-DPI scaling and <kbd>Ctrl</kbd> + <kbd>+</kbd> / <kbd>-</kbd> / <kbd>0</kbd> zoom.
> - **Readable results at any size**: compact interface names (`Gi1/0/18`), two-line target and switch cells and a labelled navigation pane that folds to icons on small windows.
> - **Verified in-app updates**: a startup check shows an **Update** pill in the title bar; the installer is checked against the published SHA-256 before it runs.
> - **Wider switch coverage**: keyboard-interactive SSH, Telnet fallback, Cisco Small Business (`SG`/`SF`/`CBS`) tables, NX-OS LLDP, CIDR and full IPv4 range input, and redacted session logs.
>
> See the full [Changelog](CHANGELOG.md) for every change.

## Highlights

| | What it gives you |
| :--- | :--- |
| **Port in seconds, not walks** | IP mode pings and reads ARP on the seed switch; MAC mode skips straight to the MAC address table. Each target ends at a switch, port, VLAN and description. |
| **Multi-hop walk** | Follows CDP and LLDP neighbors across trunks and EtherChannels, hop by hop, with loop protection and a configurable hop limit. |
| **Batch tracing** | Paste addresses, ranges or whole subnets, or import a `.txt`/`.csv` list. Up to 32 targets trace in parallel. |
| **Endpoint awareness** | Recognizes IP phones, access points, printers, cameras and servers on the far side of a port and stops there instead of treating them as switches. |
| **Evidence you can check** | Every target keeps a hop timeline and a secret-redacted session log. Results export to CSV. |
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
<summary><b>Hop Timeline</b>: every switch, egress port, VLAN and neighbor protocol for one target</summary>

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
| **Operating system** | Windows 10 or 11 (x64), macOS 12 or later (Apple Silicon or Intel), or a current 64-bit Linux desktop (x64 or ARM64) |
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
| **Windows** | x64 (installer) | `Network_Port_Tracer_Setup_v2.3.0.exe` | Run the setup wizard, then open **Network IP to Port Tracer** from Start. Installs per user, no administrator rights needed. |
| **Windows** | x64 (portable) | `Network_Port_Tracer-win-x64.zip` or `Network_Port_Tracer.exe` | Extract the ZIP and run `Network_Port_Tracer.exe`, or run the standalone executable. |
| **macOS** | Apple Silicon | `Network_Port_Tracer-osx-arm64.zip` | Extract and move `Network IP to Port Tracer.app` into Applications. |
| **macOS** | Intel x64 | `Network_Port_Tracer-osx-x64.zip` | Extract and move `Network IP to Port Tracer.app` into Applications. |
| **Linux** | x64 | `Network_Port_Tracer-linux-x64.tar.gz` | Extract, then run the binary or the included `install.sh` (below). |
| **Linux** | ARM64 | `Network_Port_Tracer-linux-arm64.tar.gz` | Extract, then run the binary or the included `install.sh` (below). |

[All release packages and SHA-256 checksums](https://github.com/LazyAutomatar/Network-IP-to-Port-Tracer/releases)

<details>
<summary><b>Linux launch and desktop installation</b></summary>

For the x64 package, run these commands from the download directory. Substitute `linux-arm64` for ARM64.

```sh
tar -xzf Network_Port_Tracer-linux-x64.tar.gz
cd linux-x64
chmod +x Network_Port_Tracer
./Network_Port_Tracer
```

For a system-wide install, run `sudo bash ./install.sh` from the extracted directory. It places the app under `/opt/networkporttracer`, adds a `network-port-tracer` launcher and creates an application-menu entry. `sudo bash ./uninstall.sh` removes them.

</details>

<details>
<summary><b>Windows SmartScreen and checking a download</b></summary>

Windows may show SmartScreen or an Unknown Publisher prompt for a new release. To confirm the installer is the published one, compare its hash with `SHA256SUMS.txt` from the same release:

```powershell
Get-FileHash .\Network_Port_Tracer_Setup_v2.3.0.exe -Algorithm SHA256
```

On macOS, if Gatekeeper blocks the first launch, right-click the app in Applications and choose **Open**.

</details>

<a id="updates"></a>

## Stay up to date

| When | What happens |
| :--- | :--- |
| **At startup** | The app quietly checks the latest release in the background. If a newer version exists, an **Update** pill appears in the title bar. Nothing downloads on its own. |
| **About → Check for Updates** | Shows the published version and its release notes next to the installed changelog. |
| **About → Review Update → Download & Install** (Windows) | Downloads the installer from the official release, verifies its SHA-256 and executable header, closes the app, upgrades silently and relaunches it. Your settings, vault and logs are kept. |
| **About → Open Release Downloads** (macOS, Linux) | Opens the release page so you can download the matching package. |

Export any CSV results you want to keep before installing an update. Updates only come from `github.com/LazyAutomatar/Network-IP-to-Port-Tracer` over HTTPS; a download with a different origin or checksum is rejected.

<a id="quick-start"></a>

## Run your first trace

```text
┌──────────────────────┐     ┌──────────────────────┐     ┌──────────────────────┐     ┌──────────────────────┐
│ 1. Resolve           │ ──► │ 2. Locate            │ ──► │ 3. Walk              │ ──► │ 4. Report            │
│ ping + ARP on seed   │     │ MAC address table    │     │ CDP / LLDP uplinks,  │     │ switch, port, VLAN,  │
│ IP -> MAC            │     │ MAC -> port, VLAN    │     │ EtherChannel members │     │ endpoint, timeline   │
└──────────────────────┘     └──────────────────────┘     └──────────────────────┘     └──────────────────────┘
```

The example traces a desk phone at `10.10.20.55` from the core switch `10.10.1.1`. Use addresses from a network you administer.

1. Open **Port Tracer** and keep **IP Address** selected. Enter `10.10.20.55` under **Targets (IPs, CIDR /24, Ranges, or MACs)**.
2. Enter `10.10.1.1` under **Seed Core Switch IP / Hostname**. Use the switch that routes the target's VLAN, so its ARP table knows the address.
3. Enter **Username** and **Password**, and an **Enable Secret** if the switch asks for one. To pick a saved login instead, tick **Use unlocked vault fallback** and choose a profile under **Quick-Fill Saved Profile**.
4. Click **Start Port Trace**. The counters and the stage badge update as each target moves through ARP, MAC lookup and neighbor checks.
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
| **Import** | A `.txt` or `.csv` file | Loads targets from the file into the target box using the same rules. |

<a id="how-a-trace-works"></a>

## How a trace works

The tracer opens an SSH session (TCP 22) to each switch on the path and falls back to Telnet (TCP 23) when SSH is unavailable. It identifies the platform, turns off paging, then runs only the read-only commands below.

| Stage | Commands sent | What the tracer takes from the output |
| :--- | :--- | :--- |
| **Session setup** | `terminal length 0` or `terminal datadump`, `terminal width 0`, `show version` | Platform family and paging behaviour |
| **ARP (IP mode, seed only)** | `ping <target> repeat 2`, `show ip arp <target>`, fallback `show arp` | The MAC address behind the IP |
| **MAC lookup** | `show mac address-table address <mac>`, fallbacks `show mac-address-table …` and the full table | Learned interface and VLAN |
| **EtherChannel** | `show etherchannel summary`, `show port-channel summary` (NX-OS), `show interface <Po>` | Physical member links behind a Port-channel |
| **Neighbors** | `show cdp neighbors detail`, `show cdp entry *`, `show cdp neighbors`, `show lldp neighbors detail`, `show lldp neighbors` | The next switch, its management IP, or an endpoint on the port |
| **Access port** | `show interface <port> description`, `show interface <port>` | Port description for the result row |

```text
ACC-FL2-SW04#show mac address-table address aabb.ccdd.eeff
          Mac Address Table
-------------------------------------------
Vlan    Mac Address       Type        Ports
----    -----------       --------    -----
  20    aabb.ccdd.eeff    DYNAMIC     Gi1/0/18
Total Mac Addresses for this criterion: 1
```

When the learned port leads to another switch, the tracer connects to that neighbor and repeats the lookup. When it leads to an endpoint, or to a port with no infrastructure neighbor, the trace ends there. A switch already visited on the same trace ends it with **Failed (Loop Detected)**; reaching the hop limit ends it with a clear error rather than a guessed port.

> [!IMPORTANT]
> Run traces from the switch that routes the target's subnet. A seed without an ARP entry for the address reports **Failed (ARP Not Found)**; in that case trace the MAC address instead, taken from DHCP, NAC or the endpoint itself.

### Supported switches

| Platform family | Paging command | Notes |
| :--- | :--- | :--- |
| **Cisco IOS / IOS-XE** (Catalyst) | `terminal length 0` | Full ARP, MAC table, CDP, LLDP and EtherChannel support |
| **Cisco Nexus NX-OS** | `terminal length 0` | Uses `show port-channel summary`; NX-OS LLDP headers handled |
| **Cisco Small Business** (`SG`, `SF`, `CBS`) | `terminal datadump` | Multi-line CDP tables and `show cdp entry *` fallback |
| **Arista EOS** | `terminal length 0` | LLDP neighbors |
| **Aruba AOS-CX, Aruba / HP ProVision** | `no page` | LLDP neighbors |
| **Dell SmartFabric OS10, PowerConnect / OS6** | `terminal length 0` | LLDP neighbors |
| **Extreme EXOS** | `disable clipaging` | LLDP neighbors |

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

The four counters show **Targets Queued**, **Ports Located**, **Active Traces** and **Unresolved / Failed**. The stage badge and progress bar follow the batch. Type in **Filter IP, switch, port, VLAN...** to narrow the table.

| Column | Shows |
| :--- | :--- |
| **Target** | The IP or MAC you entered, with the resolved MAC underneath |
| **Switch** | The access switch hostname, with its management IP underneath |
| **Port** | The access port in compact form (`Gi1/0/18`); hover for the full interface name |
| **VLAN** | The VLAN the MAC was learned on |
| **Endpoint** | Port description and any recognized endpoint |
| **Status** | `Complete`, or the reason the trace stopped |
| **Actions** | Open the hop timeline, or copy a one-line summary |

| Status | What to check next |
| :--- | :--- |
| `Complete` | Nothing. The port, VLAN and description are in the row. |
| `Failed (ARP Not Found)` | The seed switch has no ARP entry. Use a seed that routes the subnet, or trace by MAC. |
| `Failed (MAC Not Found)` | No switch on the path has learned the MAC. The endpoint may be idle; ping it and retry. |
| `Failed (No Path)` | The trace used every allowed hop without reaching an access port. Raise **Maximum L2 Switch Hops**, or check for a CDP/LLDP gap that sends the walk the wrong way. |
| `Failed (Loop Detected)` | The path returned to a switch already visited. Review CDP/LLDP on the looping links. |
| `Connection Error` | Login, reachability or timeout problem. The **Trace Logs** entry shows which. |

<a id="hop-timeline"></a>

### Hop Timeline

Pick a target from the drop-down (or use the timeline button in a result row). The summary card shows **Target / MAC**, **Final Switch**, **Access Port**, **VLAN** and **Status / Duration**. The table lists every hop: **Switch** and its IP, **Egress / Access** port, **VLAN**, **Role** (`Uplink Switch` or `Access Port (End Device)`), the neighbor **Protocol** (CDP or LLDP), **Next Hop** and **Notes**. **Copy Path** puts the whole path on the clipboard for a ticket.

<a id="trace-logs"></a>

### Trace Logs

**Trace Logs** lists every session event with its **Timestamp**, **Target** and **Event Message**. Passwords, enable secrets, keys and SNMP communities are replaced before they are displayed or written to disk. Type in **Filter by target or log text...** to narrow the list, **Copy** to take it into a ticket, **Open File** for the full log, or **Clear** to empty the view.

<a id="csv-export"></a>

### CSV export

**Export CSV** saves `Trace_Results_<date>_<time>.csv` with these columns, in this order:

`Target, Resolved MAC, Status, Switch Hostname, Switch IP, Port, Port Description, VLAN, Hops, Duration, Error`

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

The vault is a single encrypted file in your user profile (`%APPDATA%\PortTracer\Credentials\vault.json` on Windows, `~/.config/PortTracer/Credentials/vault.json` on macOS and Linux). Copy it to another computer and unlock it with the same master password to move your profiles.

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
- **Encrypted credentials.** Saved profiles use AES-256-GCM with a key derived from your master password through PBKDF2-SHA256 (600,000 iterations). Key material is wiped from memory when the vault locks. On macOS and Linux the vault file is readable by your account only.
- **Redacted logs.** Passwords, secrets, keys and SNMP communities are removed from the on-screen log and from log files.
- **Nothing leaves your computer.** No account, no telemetry, no analytics. The only outbound request the app makes on its own is the update check to the official GitHub release.
- **Verified updates.** Update downloads must come from the official release over HTTPS and match the published SHA-256 before they run.
- **Telnet is clear text.** Telnet fallback sends credentials unencrypted. Use it only on a trusted management network, or ensure switches accept SSH.

| Stored item | Location (Windows / macOS and Linux) |
| :--- | :--- |
| Settings | `%APPDATA%\PortTracer\settings.json` / `~/.config/PortTracer/settings.json` |
| Logs | `%APPDATA%\PortTracer\Logs` / `~/.config/PortTracer/Logs` |
| Credential vault | `%APPDATA%\PortTracer\Credentials\vault.json` / `~/.config/PortTracer/Credentials/vault.json` |

<a id="faq"></a>

## Troubleshooting and FAQ

<details>
<summary><b>Every target fails with "Connection Error"</b></summary>

Check that the computer reaches the seed on TCP 22 or 23, that the login works in a terminal, and that **SSH/Telnet Connect Timeout** is long enough for slow links. **Trace Logs** shows whether the failure was reachability, authentication or a timeout.

</details>

<details>
<summary><b>A trace fails with "Connection Error" partway along the path</b></summary>

The tracer connects to each next switch through the management IP its neighbor advertises over CDP or LLDP. When no address is advertised it tries the neighbor's hostname, which only works if your computer can resolve it. Enable CDP or LLDP management-address advertisement on that switch, or start a new trace with it as the seed.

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

No. It reads ARP, MAC, neighbor and interface tables. The only non-`show` commands are the session's paging and width settings, which apply to that login session only.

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
