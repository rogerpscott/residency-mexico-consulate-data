# Mexican consulate economic-solvency requirements

ResidencyMexico maintains a versioned dataset of income and savings requirements
for Mexican Temporary and Permanent Residency. ResidencyMexico is an independent
website and is not a Mexican government agency.

The December 2026 release covers all 66 Mexican consulates tracked by
ResidencyMexico, in the United States, Canada, the United Kingdom, Austria,
Germany, Italy and Spain. Figures published by the consulates themselves are kept
separate from ResidencyMexico formula estimates.

Current data: <https://residencymexico.com/data>

## Current release

- Version: `2026.12.29`
- Exported: 29 December 2026
- Coverage: 66 consulates, 17 of which have figures published by the consulate itself (66 official figures in total)
- Folder: [`releases/2026.12.29/`](releases/2026.12.29)
- License: [CC BY 4.0](LICENSE.md)

| File | Contents |
| --- | --- |
| [`official-consulate-requirements.csv`](releases/2026.12.29/official-consulate-requirements.csv) | 62 official income and savings figures from 17 consulates, one row per figure. Same columns and conventions as the August release; amounts retain the currency the consulate published. |
| [`mexico-consulate-residency-requirements-2026.csv`](releases/2026.12.29/mexico-consulate-residency-requirements-2026.csv) | All 66 consulates, one row per consulate, in local currency, with provenance and separate estimate columns. |
| [`mexico-consulate-residency-requirements-2026.json`](releases/2026.12.29/mexico-consulate-residency-requirements-2026.json) | The same 66 rows as JSON, with dataset metadata. |
| [`mexico-consulate-residency-requirements-2026-official-only.csv`](releases/2026.12.29/mexico-consulate-residency-requirements-2026-official-only.csv) | The 17 consulates with at least one official figure, one row per consulate, including 4 official dependent amounts and no estimate columns. |
| [`data-dictionary.csv`](releases/2026.12.29/data-dictionary.csv) | Definitions for `official-consulate-requirements.csv`. |
| [`mexico-consulate-residency-requirements-2026-dictionary.csv`](releases/2026.12.29/mexico-consulate-residency-requirements-2026-dictionary.csv) | Definitions for the one-row-per-consulate files. |
| [`source-notes.md`](releases/2026.12.29/source-notes.md) | Notes on individual consulates and data limitations. |

## Coverage

- 14 consulates have official figures for all four main fields: Temporary Residency income and savings, and Permanent Residency income and savings.
- 3 consulates (El Paso, Philadelphia and Portland) have official figures for some of these fields. El Paso's Temporary Residency figures, and Philadelphia's and Portland's Permanent Residency figures, are not recorded as official.
- 45 consulates have no official figures recorded, but have ResidencyMexico formula estimates in separate columns.
- 4 consulates (Boise, Phoenix, Presidio and Tucson) have neither official figures nor recorded formula estimates, so their figure fields are empty.

## Provenance

Provenance is assigned to each figure, because one consulate can publish some
requirements and not others.

- `official_site`: the consulate published the figure itself, with a source URL on `consulmex.sre.gob.mx` and a review date. Only these figures go into the official files and the main figure columns.
- `federal_formula`: ResidencyMexico calculated the figure. Estimates for the four main fields appear only in columns beginning with `residencymexico_estimate_`. They are for planning only and are not what a consulate published.
- `third_party_comparison`, `legacy_unverified` and `not_recorded`: the value is excluded from every figure column. The provenance column retains the status.

An empty cell in a CSV, or `null` in the JSON, means no figure of that type is
included. It does not mean zero. Review dates record when ResidencyMexico checked
a figure, not necessarily when the consulate published it.

El Paso (Permanent Residency) and Washington, DC (both residency types) publish
their requirements in Mexican pesos. The one-row-per-figure official CSV keeps
those original peso amounts. The one-row-per-consulate files give US dollar
conversions by ResidencyMexico and retain the original amounts in columns ending
in `_original_mxn`.

See [methodology.md](methodology.md) for details.

## Previous releases

Published releases remain unchanged so that their links and archived copies stay
valid.

- [2026.08.20](releases/2026.08.20): 26 official figures from 8 United States consulates. DOI: <https://doi.org/10.5281/zenodo.22036692>

See [CHANGELOG.md](CHANGELOG.md) for what changed between versions.

## License

[Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE.md).
Attribute the dataset to **ResidencyMexico, https://residencymexico.com/data**,
link to the license, and indicate whether changes were made.

## How to cite

> ResidencyMexico (2026). _Mexican Consulate Residency Requirements 2026_
> (Version 2026.12.29). <https://residencymexico.com/data>

```bibtex
@misc{residencymexico2026consulates,
  author       = {{ResidencyMexico}},
  title        = {Mexican Consulate Residency Requirements 2026},
  year         = {2026},
  note         = {Version 2026.12.29},
  howpublished = {\url{https://residencymexico.com/data}}
}
```

The repository includes [CITATION.cff](CITATION.cff) for citation-aware tools.
The Zenodo concept DOI for all archived versions is
[10.5281/zenodo.22036691](https://doi.org/10.5281/zenodo.22036691).
The DOI `10.5281/zenodo.22036692` refers only to the August 2026 release.
Please label any ResidencyMexico estimates as estimates when citing them.

## Upcoming 2027 update and limitations

This dataset covers 2026. The 2027 figures are expected after INEGI, Mexico's
national statistics institute, publishes the 2027 UMA (expected around January
2027) and consulates reissue their requirement sheets (expected around
1 February 2027).

These figures describe what was recorded when the sources were checked. They are
not a universal Mexican visa threshold and do not establish that an applicant is
eligible for residency. Consulates can update their instructions and can request
additional documents. The consulate's current publication and the officer's
decision govern an application. This dataset is for reference and is not legal
advice. Corrections can be sent to hello@residencymexico.com.
