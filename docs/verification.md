# Verification

| Fixture group | Automated cases |
| --- | ---: |
| Artifact staging | 3 |
| Database snapshots | 2 |
| Normalized procedure metadata | 5 |
| Synthetic executable metadata | 6 |
| **Total** | **16** |

The verification workflow requests Linux and Windows jobs using Python 3.10 and 3.13. See [GitHub Actions](https://github.com/KamilChmi/wizzard-server-infrastructure/actions/workflows/verify.yml) for actual hosted results. A configured job is not a recorded pass.

These fixtures do not satisfy the runtime acceptance gates for WIZZARD4S. I do not count them as the historical 28 portable HF11 fixtures, or as tests of real binaries, databases, or multiplayer.
