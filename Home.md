**Reproducible Linux experiments, controlled fault recovery and verifiable evidence from a local command-line toolkit.**

LinuxForge runs small, defined Linux experiments, breaks things it owns on purpose, repairs them, and records what happened in checksummed files you can check later.

![LinuxForge verification overview](https://raw.githubusercontent.com/Aditya123130/LinuxForge/v1.0.0/docs/images/dashboard-overview.png)

## Start here

| I want to | Read |
|---|---|
| Install LinuxForge | [Installation](https://github.com/Aditya123130/LinuxForge/wiki/Installation) |
| Run my first experiment | [Quick start](https://github.com/Aditya123130/LinuxForge/wiki/Quick-Start) |
| See what I can run | [Experiments](https://github.com/Aditya123130/LinuxForge/wiki/Experiments) and [Fault recovery](https://github.com/Aditya123130/LinuxForge/wiki/Fault-Recovery) |
| Look up a command | [CLI reference](https://github.com/Aditya123130/LinuxForge/wiki/CLI-Reference) |
| Understand the design | [Architecture](https://github.com/Aditya123130/LinuxForge/wiki/Architecture) |
| Know what it must not be used for | [Safety boundaries](https://github.com/Aditya123130/LinuxForge/wiki/Safety-Boundaries) and [Limitations](https://github.com/Aditya123130/LinuxForge/wiki/Limitations) |
| Fix a problem | [Troubleshooting](https://github.com/Aditya123130/LinuxForge/wiki/Troubleshooting) |

## How it works

```mermaid
flowchart LR
  YAML[Experiment YAML] --> Check[Strict schema and operation registry]
  Check --> Run[Preflight, run, assert, recover, clean up]
  Run --> Native[Host: read-only or private workspace]
  Run --> Bundle[Evidence bundle with checksums]
  Run --> Docker[Rootless Docker lab]
  Bundle --> Pages[Offline reports and overview]
```

## Version 1.0.0 at a glance

| | |
|---|---|
| Experiments | 36 of 60 planned |
| Fault scenarios | 5 of 10 planned |
| Benchmark campaigns | 7 of 8 planned, 30 measured trials each |
| Service lab | DNS, SSH, Apache/PHP and MariaDB in rootless Docker |
| Platform | Linux or WSL2, Python 3.12 to 3.14 |
| Licence | Apache-2.0 |

LinuxForge is educational software, not a security sandbox or a production tool. Independent human security and code reviews are still outstanding.

[Download 1.0.0](https://github.com/Aditya123130/LinuxForge/releases/tag/v1.0.0) · [Source code](https://github.com/Aditya123130/LinuxForge) · [Report a bug](https://github.com/Aditya123130/LinuxForge/issues/new/choose) · [Report a security problem privately](https://github.com/Aditya123130/LinuxForge/security/advisories/new)
