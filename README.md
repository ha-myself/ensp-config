# ensp-config

Claude Code skill for programmatic configuration of Huawei eNSP virtual network devices via Flask REST API.

## Supported Devices

- AR2220 (Router)
- S5700 (Core/Aggregation Switch)
- S3700 (Access Switch)
- USG5500 (Firewall)
- AC6605 (Wireless Controller)

## Skill Structure

```
ensp-config/
├── SKILL.md                    # Main skill definition
└── references/
    └── api-reference.md        # Flask REST API reference
```

## Prerequisites

1. eNSP emulator running with devices online
2. Devices exposed via Telnet on `127.0.0.1:2000+`
3. Flask management server (`app.py`) running on `127.0.0.1:5000`
4. Claude Code with skills enabled

## Quick Start

```powershell
# 1. Start Flask server
cd <project-dir>; python app.py

# 2. Scan devices
Invoke-RestMethod -Uri "http://127.0.0.1:5000/api/devices/scan?start=2000&end=2100"

# 3. Connect to a device
$body = @{port=2000} | ConvertTo-Json
Invoke-RestMethod -Uri "http://127.0.0.1:5000/api/devices/connect" -Method POST -Body $body -ContentType "application/json"

# 4. Send batch commands
$cmds = @("system-view","sysname Core-SW-01","vlan batch 10 20 30")
$body = @{path="127.0.0.1:2000"; commands=$cmds} | ConvertTo-Json -Depth 3
Invoke-RestMethod -Uri "http://127.0.0.1:5000/api/devices/batch_command" -Method POST -Body $body -ContentType "application/json"
```

## Installation

Copy `SKILL.md` and `references/` into your Claude Code skills directory:

```
~/.claude/skills/ensp-config/
```

## Workflow

1. **Discover** — Scan TCP ports 2000-2100 for online devices
2. **Identify** — Read hostname prompts to build port-to-device mapping
3. **Configure** — Bottom-up (access → aggregation → core → egress → ISP), 5 commands at a time with error checking
4. **Verify** — `display` commands on every device to confirm config
5. **Connectivity Test** — Layer-by-layer ping tests

## License

MIT
