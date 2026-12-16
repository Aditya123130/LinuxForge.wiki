LinuxForge breaks things on purpose, so it has firm limits on what it may touch. It is educational software, **not** a hardened sandbox. Only run experiment definitions you trust.

## What LinuxForge may touch

| Environment | Allowed | Not allowed |
|---|---|---|
| Your system | Reading system information; files in its own workspace; processes it started | Changes outside the workspace, or to packages, accounts, networking, firewall, disks or services |
| Rootless Docker | Its own labelled containers and networks, with limits on memory and the number of processes | Privileged containers, host networking, the Docker socket, or containers it does not own |

Service ports are published on `127.0.0.1` only, so other machines cannot reach the lab.

## What it never does

- Run experiments as root or use `sudo`
- Run shell commands taken from a definition
- Write to physical disks or Windows partitions
- Stop processes it did not start
- Run a global Docker clean-up
- Report a pass when recovery failed or cleanup could not be verified

## Your data

- Evidence files redact your hostname, username, home path, IP addresses and secrets.
- Lab credentials are generated for each lab and are not printed in reports.
- Reports are static files. Nothing is uploaded.

Check a bundle yourself before you share it.

## Report a problem

If LinuxForge crosses one of these limits, [report it privately](https://github.com/Aditya123130/LinuxForge/security/advisories/new). The [security policy](https://github.com/Aditya123130/LinuxForge/blob/v1.0.0/SECURITY.md) explains what to include. The [full safety rules](https://github.com/Aditya123130/LinuxForge/blob/v1.0.0/docs/safety-boundaries.md) are in the repository.
