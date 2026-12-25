# WIZZARD Server Infrastructure

**WIZZARD Interactive** · Python and SQL systems engineering

[![Verification](https://github.com/KamilChmi/wizzard-server-infrastructure/actions/workflows/verify.yml/badge.svg?branch=main)](https://github.com/KamilChmi/wizzard-server-infrastructure/actions/workflows/verify.yml)

I use four independent checks to distinguish build integrity from runtime readiness: artifact inventory, executable and symbol metadata, database identity and state, and SQL procedure contracts. The examples below demonstrate those checks with synthetic inputs.

| Demonstration | What I verify |
| --- | --- |
| [Artifact staging](src/staged_artifacts.py) | Declared artifact set, SHA-256 integrity, promotion of an isolated candidate and preservation of the accepted baseline. |
| [Database snapshot policy](src/database_snapshot_policy.py) | Exact database identity and agreement across two observations of the expected read-only state. |
| [Procedure contract query](src/procedure_contract.sql) · [SQLite fixtures](src/procedure_contract_test.py) | Differences in normalized parameter metadata, or a malformed comparison fixture. |
| [Executable metadata policy](src/windows_executable_policy.py) | A defensive x86 build-promotion policy using synthetic mitigation flags and exact executable/symbol identity. |

[Architecture and limits](docs/architecture.md) · [Verification](docs/verification.md) · [Provenance](docs/provenance.md) · [WIZZARD4S case study](https://github.com/KamilChmi/KamilChmi/blob/main/projects/wizzard4s/README.md)

## WIZZARD4S development milestone — December 25, 2026

My private Windows development reports record **7/7 running services** after HF35 deployment and **167/181 SQL requirements (92.3%)**, up from 76/181. I improved transactional character persistence, packet validation and deployment rollback. Online gameplay remains blocked. These are separate project results, not results of the 16 synthetic fixtures in this repository.

## Quick Start

Use Python 3.10+ and its standard-library SQLite module. No package installation, credentials, network access, server, proprietary files or private configuration are needed.

```sh
python -m unittest discover -s src -p '*.py' -v
```

## Verification

All 16 fixtures passed in each of four [Windows and Linux CI jobs](https://github.com/KamilChmi/wizzard-server-infrastructure/actions/runs/50604335500) across Python 3.10 and 3.13. The checks use synthetic metadata and SQLite; they do not inspect production executables or connect to a live SQL Server. The [WIZZARD4S case study](https://github.com/KamilChmi/KamilChmi/blob/main/projects/wizzard4s/README.md) records the separate build and runtime milestones.

### Join the conversation

Follow WIZZARD4S engineering updates and discuss the systems behind the games in the [official WIZZARD Interactive Discord](https://discord.gg/K6xVHGqWfK).
