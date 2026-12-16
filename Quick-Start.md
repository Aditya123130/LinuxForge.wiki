This takes a few minutes and needs no Docker. [Install LinuxForge](https://github.com/Aditya123130/LinuxForge/wiki/Installation) first, and run the commands from the checkout.

## 1. Run an experiment

```bash
.venv/bin/linuxforge inspect EXP-001
.venv/bin/linuxforge run EXP-001
```

`inspect` shows what the experiment would do without doing it. `run` executes it, checks its assertions, cleans up and writes an evidence bundle to `evidence/`, in a directory named after the run ID.

## 2. Verify the evidence

```bash
bundle=$(ls -d evidence/2*/ | tail -1)
.venv/bin/linuxforge verify-evidence "$bundle"
```

This recomputes every checksum in the newest bundle. It proves that the files have not changed since they were written. It does not prove who wrote them.

## 3. Inject a fault and recover from it

```bash
.venv/bin/linuxforge fault FLT-07
```

FLT-07 modifies a file that LinuxForge owns, detects the change, restores the file and checks its original SHA-256. Nothing outside the run's private workspace is touched.

## 4. Open the reports

```bash
bundle=$(ls -d evidence/2*/ | tail -1)
.venv/bin/linuxforge report "$bundle" -o report.html
.venv/bin/linuxforge coverage --html overview.html
```

Open both files in a browser. They work offline and need no server. LinuxForge refuses to overwrite an existing report, so choose a new name when you repeat this.

## 5. Try the service lab (needs rootless Docker)

```bash
make lab-images
.venv/bin/linuxforge lab up
.venv/bin/linuxforge run --suite day3
.venv/bin/linuxforge fault FLT-01
.venv/bin/linuxforge lab down
```

The lab runs DNS, SSH, Apache/PHP and MariaDB on your machine only. `lab down` removes it and checks that nothing is left.

## Where to go next

- [Experiments](https://github.com/Aditya123130/LinuxForge/wiki/Experiments): what is available and how definitions work
- [Fault recovery](https://github.com/Aditya123130/LinuxForge/wiki/Fault-Recovery) and [benchmarks](https://github.com/Aditya123130/LinuxForge/wiki/Benchmarks)
- [Dashboard and reports](https://github.com/Aditya123130/LinuxForge/wiki/Dashboard-and-Reports)
- [CLI reference](https://github.com/Aditya123130/LinuxForge/wiki/CLI-Reference) and [troubleshooting](https://github.com/Aditya123130/LinuxForge/wiki/Troubleshooting)
