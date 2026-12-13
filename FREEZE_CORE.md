# Freeze of the core track (`freeze-core`)

Date: 2026-12-11. Previous public commitment: `protocol-v1`.

This record was pushed before any held-out test prediction was unsealed. Every model, tuning selection,
threshold and decision below was fixed on development data (B-DEV) by the rules in `PROTOCOL.md`, and the
test-set predictions were scored and sealed before this push.

## Commitments

| What | Value |
|---|---|
| Freeze record (every frozen file, run and selection), SHA-256 | `0aabca7ebe64cf6b8b78522be9b2c5c21f3738affc5934d22ad67306da6cb429` |
| Freeze manifest file `freeze/core/manifest.json`, SHA-256 | `0aabca7ebe64cf6b8b78522be9b2c5c21f3738affc5934d22ad67306da6cb429` |
| Sealed-prediction manifest, SHA-256 | `c697382a53a1e5e4be1b4b3400fd0acdf002426721c12cc6c9687cb66c80aa25` |
| Sealed prediction files | 196 |
| Code commit (signed tag `freeze-core` in the private code repository) | `1907b53747980542a271875b7f81925ddc648833` |
| Container image, SHA-256 | `bb8d322415d40b5071024c15666527b59504c9216b817cd847877b5cb1b74b43` |
| Frozen | 30209 files, 55 runs, 41 selection records |

`PROVENANCE.md` and `protocol.yaml` are unchanged since `protocol-v1`. `PROTOCOL.md` has only gained 2
row(s) at the end of its decision register (dated 2026-12-07, 2026-12-10); no earlier line was changed, as
`git diff protocol-v1 freeze-core -- PROTOCOL.md` shows in this repository. `DEVIATIONS.md` is updated with
every deviation recorded before the freeze. The hashes of all protocol files at both tags are in
`hashes/protocol-v1.json` and `hashes/freeze-core.json`.

## Decisions fixed at the freeze

1. **H1 stays confirmatory.** The pre-specified margin-fallback condition was not met.
2. **G2 method gate: passed** on criterion (b); criterion (a) was not met. The method goes forward to the
   confirmatory analysis.
3. **H6b is estimation only.** Its binding validation kept error control but did not reach the required
   interval coverage. As pre-specified, H6b is reported as an estimate without a test, family B uses the
   fallback graph, and H7a and H7b keep their alpha.
4. **Band v = `<50`**, chosen by the pre-specified rule and confirmed by a second, independent computation.
5. **One run left out on purpose:** `e7/ec4564b38742` (trained at a rounded learning rate; `DEVIATIONS.md`,
   entry 7).

## How to check

The freeze and sealed manifests stay on the cluster and are given to reviewers on request; their SHA-256 must
match the values above. The tag `freeze-core` in this repository is signed with the same key as `protocol-v1`.
