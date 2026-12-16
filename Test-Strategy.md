Version 1.0.0 was released with 1,246 automated tests, all passing on the release machine, including the Docker and browser tests.

## Kinds of test

| Kind | What it checks |
|---|---|
| Unit | Schema, operations, assertions, timing, redaction and checksums |
| Integration | Real host commands and files |
| Docker | Containers, the service lab and fault scenarios |
| Security | Unsafe input, path escapes, ownership and resource limits |
| Recovery | Successful, failed and interrupted recovery |
| Browser | Report pages in a real browser, including accessibility |
| Regression | Defects that were fixed and must stay fixed |
| Command line | Commands, exit codes and a clean installation |

A test that needs something your machine does not have is skipped with a reason. It is never counted as passed.

## Where tests run

| Command | Runs | Needs Docker |
|---|---|---|
| `make check` | Linting, type checks, ShellCheck and every available test | Only for the Docker tests |
| `make ci` | The same steps as hosted CI | No |

Hosted CI runs on Ubuntu 24.04 with Python 3.12, 3.13 and 3.14. It does not run the Docker or browser tests.

## Benchmarks

Each campaign has 3 warm-up runs and 30 measured trials. Every trial is kept, including failures, and the report gives the median, minimum, maximum and 95th percentile. The results describe one machine and should not be compared with other systems. See [Benchmarks](https://github.com/Aditya123130/LinuxForge/wiki/Benchmarks).

## What testing does not show

Automated tests and AI-assisted reviews do not replace an independent human review. The security and code reviews by a person are still outstanding. See [Limitations](https://github.com/Aditya123130/LinuxForge/wiki/Limitations).

The [full test strategy](https://github.com/Aditya123130/LinuxForge/blob/v1.0.0/docs/test-strategy.md) is in the repository.
