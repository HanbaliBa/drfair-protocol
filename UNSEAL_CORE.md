# Core unsealing (`unseal-core`)

U1a ran on 2026-12-13 and U1b on 2026-12-14. **This record was pushed before any core result was read.**
Previous public commitment: `freeze-core`.

## Commitments

| What | Value |
|---|---|
| U1a record (the arm-B1 components fitted on M-DEV, no metric), manifest SHA-256 | `a834f4f42193f43c03a871b61322302c3f750ba1e61da9ce4a46917f42289059` |
| `unseal_core` record (every declared U1b output), manifest SHA-256 | `48ac566ba0c4b149f3c7532d4e0df02efc3a2b2833981cbab5762d922fc33b7a` (20 files) |
| The unsealed files and their SHA-256 | `unseal_inventory.txt` |
| Sealed-prediction manifest (unchanged since `freeze-core`) | `c697382a53a1e5e4be1b4b3400fd0acdf002426721c12cc6c9687cb66c80aa25` |
| Code commit of the signed `unseal-core` tag (private code repository) | `3998c5dec1c1d7b3e8732d49f89c11f7d06b133e` |
| Code commit that records `DEVIATIONS.md` entry 9 | `c13e12b0021a2b40d9a34006b65ad19e5143b169` |

`PROTOCOL.md`, `PROVENANCE.md` and `protocol.yaml` are unchanged since `freeze-core`.

## Deviations recorded since `freeze-core`

- **Entry 8** (2026-12-14): the descriptive tabular-baselines step stopped on a locked-set patient without
  hypertension; such a patient is scored by the frozen core4 model of the same learner. No confirmatory analysis
  depends on that step.
- **Entry 9** (2026-12-15): pre-specified core analyses that were missing from the declared U1b step list (equity,
  shift attribution, parts of D10, missing-metadata robustness, reliance). Their handling and every implementation
  choice the protocol left open were fixed **before any core result was read**: see the entry and its appendix in
  `DEVIATIONS.md`. Rule: no new forward pass of an image model on locked-set images.

## How to check

The results, released with the paper, must match the SHA-256 in `unseal_inventory.txt`, and that list must hash to
the record above. The tag `unseal-core` in this repository is signed with the same key as `protocol-v1` and
`freeze-core`.
