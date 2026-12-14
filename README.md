# Computationally Recoverable Grid Capability, Paper I: Certified Opportunity Assessment for Electrical Systems

## Manuscripts and preservation · December 13, 2026

[Manuscript and PDF catalog](docs/ARTIFACT_CATALOG.md) · [File identities and compilation gaps](docs/artifact-manifest-2026-12-13.json).

The catalog identifies the files actually present and distinguishes manuscript artifacts from code, data, or a web resource.


**Version 1.0** · Justin Candler · Nous Independent Research · 28 November 2026

**[Zenodo DOI 10.5281/zenodo.24622453](https://doi.org/10.5281/zenodo.24622453)** is the main link for Paper I and its practitioner companion, *How Much Can Better Grid Scheduling Save?* Both PDFs and their editable sources are available in that record.

| File | Contents |
| --- | --- |
| [Paper I](CRGC_Paper_I_v1.0.pdf) | Finalized manuscript |
| [Editable source](CRGC_Paper_I_v1.0_Source.zip) | LuaLaTeX source, build script, and required title-page asset |
| [April exact replay](CRGC_April_Exact_Replay_v1.0.zip) | Frozen benchmark input, checker, original-model witnesses, documented controls, and replay receipts |
| [Evidence index](CRGC_Paper_I_v1.0_Evidence_Index.zip) | Claim scope, evidence availability, and verification summaries |

## Reproduce the April benchmark

Extract the replay ZIP to an empty directory. Run `python3 VERIFY_APRIL.py` for the hash, branch coverage and exact decision checks. Run `python3 VERIFY_APRIL.py --full` to reconstruct the frozen model and reprice the schedules and floor from the original model rows. The checker uses Python’s standard library.

The replay covers one 48-hour PGLib-UC conventional unit-commitment benchmark. Non-April W03–W08 results are historical reports with the availability limits recorded in the evidence index. W09 remains prospective.

[SHA-256 manifest](SHA256SUMS.txt) · [Verification receipt](PREPUBLICATION_VERIFICATION.json) · [Rights and attribution](RIGHTS_AND_ATTRIBUTION.md)
