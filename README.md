# DS2V research input cases

Four small `DS2VD.DAT` input files from the Roohi research-group archive,
released separately from the DS2V program for provenance and reproducibility.

## Important scope boundary

This repository contains input data only. It does **not** contain G. A. Bird's
DS2/DS2V source code, executable, GUI, documentation, or other third-party
software. Users must obtain compatible DS2V software independently and comply
with its terms.

## Files

| Path | Bytes | SHA-256 |
| --- | ---: | --- |
| `cases/group_cases/DS2VD_case_01.DAT` | 561 | `925E7E2005AAFA8C13DE4930EED1840353F29782CB65588F252912A63D516D0C` |
| `cases/group_cases/DS2VD_case_02.DAT` | 396 | `614C0744B1C1CF156D98115BF8B538C936B90DAB5F879E91AAFDDB8AC03BE2B6` |
| `cases/group_cases/DS2VD_case_03.DAT` | 514 | `7501BCAE1B51F9C7F8FC3070F9591C30848D247C89E0296F8B8C248B56F69714` |
| `cases/airfoil_case/DS2VD.DAT` | 711 | `8CBC46E632AEF28C6E1CE13DF8B4ABCBEBFE10032B01A88F09B58F1175F55C6B` |

The three generic cases are deliberately numbered rather than assigned
physical labels that are not documented in the surviving files. The fourth
case preserves the only reliable local classification: airfoil research.

## Verification

On PowerShell:

```powershell
Get-ChildItem cases -Recurse -File | Get-FileHash -Algorithm SHA256
```

Compare the results with `MANIFEST.csv`.

## Provenance and release status

Ehsan Roohi confirmed that these four input files belong to the research group
and authorized their public release on 2026-08-27. Original local paths and
renaming decisions are recorded in `PROVENANCE.md`.

No software license is applied to DS2V itself because DS2V is not included.
No additional license grant for the group case data is asserted in this first
archival release; contact the repository owner for reuse terms beyond GitHub's
standard public-repository access.

## Citation

Use the repository citation metadata in `CITATION.cff` and cite the relevant
research paper separately when a case can be associated with a publication.
