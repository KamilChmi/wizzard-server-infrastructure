# WIZZARD Server Infrastructure

**WIZZARD Interactive** · Python and SQL systems engineering

[![Verification](https://github.com/KamilChmi/wizzard-server-infrastructure/actions/workflows/verify.yml/badge.svg?branch=main)](https://github.com/KamilChmi/wizzard-server-infrastructure/actions/workflows/verify.yml)

I separate four questions that are easy to conflate during legacy server modernization: whether the build artifacts match their manifest, whether executable and symbol observations satisfy a local policy, whether two database contexts agree, and whether a procedure's metadata matches its expected contract. These independent programs illustrate those gates with synthetic inputs.

| Demonstration | What I verify |
| --- | --- |
| [Artifact staging](src/staged_artifacts.py) | Declared artifact set, SHA-256 integrity, promotion of an isolated candidate and preservation of the accepted baseline. |
| [Database snapshot policy](src/database_snapshot_policy.py) | Exact database identity and agreement across two observations of the expected read-only state. |
| [Procedure contract query](src/procedure_contract.sql) · [SQLite fixtures](src/procedure_contract_test.py) | Differences in normalized parameter metadata, or a malformed comparison fixture. |
| [Executable metadata policy](src/windows_executable_policy.py) | A defensive x86 build-promotion policy using synthetic mitigation flags and exact executable/symbol identity. |

[Architecture and limits](docs/architecture.md) · [Verification](docs/verification.md) · [Provenance](docs/provenance.md) · [WIZZARD4S case study](https://github.com/KamilChmi/KamilChmi/blob/main/projects/wizzard4s/README.md)

## Quick Start

Use Python 3.10+ and its standard-library SQLite module. No package installation, credentials, network access, server, proprietary files or private configuration are needed.

```sh
python -m unittest discover -s src -p '*.py' -v
```

The samples do not start a service, attempt login or modify a database. The historical server build milestone and its inactive runtime-preparation checkpoint are documented separately.
