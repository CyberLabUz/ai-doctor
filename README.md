# ai-doctor — AI-assisted PC diagnostics from a bootable USB

> Boot a sick PC from a USB stick, collect a hardware and persistence snapshot
> **without starting the installed Windows**, and get an expert-style verdict
> from the Claude API in a minute.

`ai-doctor` is a field tool for technicians. It runs inside **WinPE** (Sergei
Strelec build, booted through **Ventoy**), so it works even when the machine's
own OS is broken, infected or too slow to use. It reads the installed Windows
**offline**, writes a plain-text and an HTML report to the USB stick, and asks
Claude for a practical verdict in Russian: overall health, disk/RAM warnings,
suspicious autostart entries and next steps.

It is one half of a pair of portfolio projects:

| Project | Role |
|---|---|
| **ai-doctor** | field diagnostics: one PC, on site, offline OS |
| **trk-monitor** | 24/7 server-room monitoring: many hosts, always on |

---

## How it works

```
Ventoy USB ──► WinPE (Strelec) ──► run.cmd ──► ai-doctor.ps1
                                                 │
            ┌────────────────────────────────────┤ collect (read from WMI + offline disk)
            │  system · RAM modules · disks · SMART · installed Windows
            │  offline registry autostart · Startup folder · suspicious executables
            ▼
       report_<time>.txt ──► Claude API (Messages, TLS 1.2) ──► verdict in Russian
                                                 │
                                                 ▼
                                   report_<time>.html (opens automatically)
```

1. Boot the target PC from the Ventoy stick and choose the Strelec WinPE image.
   Secure Boot stays on: Ventoy's key is enrolled once through **MOK Manager**.
2. Connect WinPE to the network and double-click `run.cmd` in the `AI` folder.
3. The script collects data, saves the TXT report, sends it to Claude, prints
   the verdict and opens the HTML report.

Without internet or without an API key, the local TXT/HTML report is still
produced; only the AI section is replaced with a short notice.

## What it collects (current version)

| Section | Source | Notes |
|---|---|---|
| System | `Win32_ComputerSystem`, `Win32_BIOS`, `Win32_Processor` | vendor, model, BIOS, CPU cores/threads, total RAM |
| RAM modules | `Win32_PhysicalMemory` | slot, size, speed, manufacturer (inventory, not a memory test) |
| Disks | `Win32_DiskDrive` | model, size, interface, status |
| SMART | `MSStorageDriver_FailurePredictStatus`, `Get-StorageReliabilityCounter` | failure prediction; temperature, power-on hours and error counters where WinPE exposes them |
| Installed Windows | first volume with `Windows\System32\ntoskrnl.exe` | used as the target for all offline checks |
| Autostart | a **copy** of the offline `SOFTWARE` hive, loaded with `reg load` | `Run`, `RunOnce`, `Wow6432Node\...\Run`, values read raw (`%windir%` kept) |
| Startup folder | `ProgramData\...\StartUp` | all-users startup items |
| Suspicious files | `Windows\Temp`, `\Temp`, `Users\Public` | `.exe .scr .bat .vbs`, listed only, never executed |
| Collection log | built in | which checks ran, were switched off or failed |
| AI verdict | Claude API | health verdict, warnings, suspicious entries, concrete next steps |

Each check is a module with an on/off flag at the top of the script
(`$MOD_SYSTEM`, `$MOD_RAM`, `$MOD_DISKS`, `$MOD_AUTOSTART`, `$MOD_SUSPICIOUS`,
`$MOD_AI`). A failing module is logged and never stops the run.

Example of the AI section (real run on a Lenovo laptop, shortened):

> **Overall verdict:** no signs of hardware problems or malware. SMART was not
> exposed by this WinPE build, so SSD wear remains unchecked; RAM is 2×8 GB
> dual channel; autostart entries are legitimate (Realtek audio, Edge WebView
> cleanup, Foxit quick-launch, which can be disabled).

## Engineering under WinPE constraints

WinPE ships a stripped-down Windows PowerShell 5.1. Each rule below came from a
real failure during field testing:

- **ASCII-only source.** Cyrillic text broke the 5.1 parser through a code-page
  mismatch, so all Russian text comes from the AI response, never from the script.
- **Hand-built JSON.** `ConvertTo-Json` was unreliable in this build; the request
  body is assembled with a small escaping helper.
- **No `Invoke-RestMethod` / `ConvertFrom-Json`.** Both need
  `System.Web.Extensions`, which WinPE lacks. The script uses
  `Invoke-WebRequest -UseBasicParsing`, reads the raw byte stream, decodes UTF-8
  and extracts the answer with a regex.
- **CIM → WMI fallback.** The WMI service may be idle, so the script starts
  `Winmgmt` and falls back from `Get-CimInstance` to `Get-WmiObject`.
- **TLS 1.2 forced** for the HTTPS call.
- **PowerShell by full path.** It is not on `PATH` in WinPE; `run.cmd` resolves it.
- **No external dependencies.** HTML escaping, JSON escaping and response
  parsing are all self-written.

## Security and ethics

- The API key is read from `anthropic.key` next to the script or from the
  `ANTHROPIC_API_KEY` environment variable. It is never hard-coded or printed,
  and `.gitignore` excludes `*.key` and `report_*`.
- The target disk is not written: registry hives are copied to a temp folder
  and only the copy is loaded. Suspicious files are only listed, never executed.
- The BIOS serial is masked (`****` + last 4) in what goes to the API unless
  `$SEND_SERIAL` is on; the local report keeps it. File paths are still sent.
  Use only on machines you own or are authorized to service.
- Scope is honest: it **diagnoses, it does not repair**. Malware detection is
  light (autostart + risky folders); for cleaning use a dedicated scanner such
  as Dr.Web CureIt or Kaspersky KVRT. The AI cannot see physical faults.

## Repository layout

```
AI/
├── ai-doctor.ps1   main script (collect → report → Claude → HTML)
├── run.cmd         launcher: finds PowerShell, runs the script
├── README.txt      field guide for the technician
├── anthropic.key   API key (not in the repository)
└── report_*.txt / report_*.html   generated per run (not in the repository)
```

## Roadmap

**P1 — dashboard**
- [ ] Structured result per check (`name, status OK|WARN|CRIT, value, note`)
      and an overall **Health Score 0–100**; save `report_*.json` for history.
- [ ] HTML dashboard: big score badge, one colored card per module, dark
      monitoring-panel look, pure inline CSS.

**P2 — deeper diagnostics**
- [ ] NVMe health through bundled `smartctl -a -j` (wear %, power-on hours,
      media errors, temperature, TB written), WMI as fallback.
- [ ] Stronger offline persistence checks: per-user `NTUSER.DAT` Run keys,
      services (`SYSTEM` hive), scheduled tasks, WMI subscriptions.
- [ ] SHA256 hashes of suspicious files with optional VirusTotal lookup.
- [ ] Installed software, network adapters and battery wear.

**P3 — autonomy**
- [ ] Move the module flags and model name to a `config.ini`.
- [ ] Offline LLM mode (Ollama) for sites without internet.

## Tech stack

PowerShell 5.1 · WinPE (Sergei Strelec) · Ventoy + MOK Secure Boot ·
WMI/CIM · offline registry hives · Claude API (Messages) · HTML/CSS
