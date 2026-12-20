# Architecture and evidence boundaries

## I keep build, promotion and runtime separate

I treat compilation/linking, artifact verification, inactive preparation and an authorized runtime test as distinct milestones. A verified artifact set is a build result, not evidence that a service started or that gameplay works.

```mermaid
flowchart LR
    B[Build and link] --> A[Check artifact identity]
    A --> S[Stage an inactive candidate]
    S -. separate authorization .-> T[Runtime verification]
    D[Database and procedure prerequisites] -. separate evidence .-> T
```

## Artifact and executable checks

I stage a fixed synthetic inventory in a temporary directory, read back its bytes and compare its manifest hashes before renaming the verified stage. The accepted baseline is out of write scope. This is a trusted, single-writer staging example; it is not a resilient installer, multi-file rollback journal, or signature verification system. Hash agreement assumes a trusted manifest.

The executable sample checks a typed, synthetic observation record against one x86-only policy: expected architecture, mitigation observations, validated SafeSEH handler count and matching CodeView/PDB GUID and age. It neither parses real binaries nor attests that any binary is secure. I keep native tooling results and their artifact identity separate from application runtime acceptance.

## Database identity and procedure shape

I use the snapshot sample to reject disagreement between separately observed metadata contexts; it does not connect to a database. The SQLite procedure fixture compares a read-only, normalized input contract, including ordinal, name, type, length, precision, scale and direction. It does not establish SQL Server collation/type semantics, permissions, procedure behavior, persistence, runtime safety or connectivity.

No operational connection information, private schema or authentication implementation is included.
