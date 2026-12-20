# Verification

| Fixture group | Automated cases |
| --- | ---: |
| Artifact staging | 3 |
| Database snapshots | 2 |
| Normalized procedure metadata | 5 |
| Synthetic executable metadata | 6 |
| **Total** | **16** |

The verification workflow requests Linux and Windows jobs using Python 3.10 and 3.13. The [initial hosted run](https://github.com/KamilChmi/wizzard-server-infrastructure/actions/runs/50603578817) passed all 16 cases on Windows and Linux with Python 3.10 and 3.13 (four successful jobs, the same 16 fixtures in each). See [GitHub Actions](https://github.com/KamilChmi/wizzard-server-infrastructure/actions/workflows/verify.yml) for the latest results.

These fixtures do not satisfy the runtime acceptance gates for WIZZARD4S. I do not count them as the historical 28 portable HF11 fixtures, or as tests of real binaries, databases, or multiplayer.
