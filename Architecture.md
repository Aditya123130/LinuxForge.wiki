LinuxForge is a Python command-line program. It reads experiment definitions, runs them through a fixed set of operations, and writes the result to files that can be checked later. There is no server and no background service.

## From definition to report

```mermaid
flowchart LR
  YAML[Experiment YAML] --> Check[Strict schema and operation registry]
  Check --> Run[Preflight, run, assert, recover, clean up]
  Run --> Native[Host: read-only or private workspace]
  Run --> Bundle[Evidence bundle with checksums]
  Run --> Docker[Rootless Docker lab]
  Bundle --> Pages[Offline reports and overview]
```

## Life of a run

| Phase | What happens |
|---|---|
| Created, validated | The definition is loaded with strict limits. An unknown field or operation stops the run before anything executes. |
| Preflight | LinuxForge refuses to run as root and checks every capability the experiment needs. If one is missing, the result is BLOCKED and nothing executes. |
| Executing | Registered operations run, each with a deadline. |
| Asserting | The results are compared with the expected values. |
| Cleanup | Always runs, also after an error or Ctrl+C. A run with unverified cleanup cannot pass. |
| Finalized | The evidence bundle is written. If it cannot be written, the result is ERROR. |

## Main parts

All paths are inside [`src/linuxforge/`](https://github.com/Aditya123130/LinuxForge/tree/v1.0.0/src/linuxforge).

| Part | Where | Responsibility |
|---|---|---|
| Command line | `cli.py` | 12 commands, most with `--json` output |
| Definitions | `core/schema.py`, `core/yamlsafe.py`, `core/registry.py` | Safe YAML loading, strict models and the closed registry of 100 operations |
| Engines | `core/lifecycle.py`, `core/executor.py`, `core/recovery.py`, `benchmarking/` | Running, time limits, fault recovery and measured trials |
| Operations | `operations/` | The code behind each operation, grouped by topic |
| Backends | `backends/`, `lab/` | The host, single rootless containers and the Compose service lab |
| Evidence | `evidence/` | Bundles, checksums, verification, reports and the overview |
| Safety | `safety/` | Root refusal, redaction, and path and storage guards |

## Key design decisions

- **Definitions are data.** YAML names an operation and its arguments. It cannot contain a shell command.
- **Commands are argument lists.** They never pass through a shell, and their time and output are limited.
- **Only owned things are changed.** LinuxForge acts on its own files, processes and labelled containers.
- **Docker is rootless.** LinuxForge does not use the root Docker daemon.
- **Reports come from verified files.** The checksums are checked before a page is rendered.

The [full architecture record](https://github.com/Aditya123130/LinuxForge/blob/v1.0.0/docs/architecture.md) has the original design review and every decision.
