# Methodology

## Inclusion rule for official figures

An official figure is included only when all of the following are present:

1. A monetary amount published by the named Mexican consulate or another SRE
   page under `consulmex.sre.gob.mx`.
2. A consulate or SRE source URL supporting that particular visa type and
   evidence route. For El Paso's Permanent Residency figures, the recorded URL
   is the consulate's home page; the amounts were taken from its Permanent
   Resident Visa sheet.
3. A recorded verification date.
4. Enough context to distinguish monthly income from a maintained savings or
   investment balance.

Provenance is assigned per figure. A Temporary Residency page does not support
a Permanent Residency figure merely because both values belong to the same
consulate.

## How the figures were classified

ResidencyMexico reads each consulate's own requirement sheets and visa pages and records the source URL and the date it checked each figure. The methodology is described at [https://residencymexico.com/data](https://residencymexico.com/data).

This export comes from the public file [https://residencymexico.com/data.json](https://residencymexico.com/data.json). Each figure was classified using that file's field-level provenance, because a single consulate can publish some requirements and not others.

- `official_site`: the consulate published the figure itself. Only these figures go into the main figure columns.
- `federal_formula`: ResidencyMexico calculated the figure. These appear only in columns beginning with `residencymexico_estimate_`.
- `third_party_comparison`, `legacy_unverified` and `not_recorded`: the value is excluded from every figure column. The corresponding provenance column retains the status.

Formula estimates are for planning only and should not be cited as a consulate's requirement. They are based on Mexico's UMA (Unidad de Medida y Actualización), which is 117.31 MXN per day from 1 February 2026. The federal amounts are 680 days of UMA for Temporary Residency monthly income, 11,460 for Temporary Residency savings, 1,140 for Permanent Residency monthly income and 45,850 for Permanent Residency savings, converted to local currency. Some estimates, including those for the United States, equal the lowest published figure in that country and are higher than a direct conversion at the export date's exchange rate. Consulates set their own conversion rates, so published local amounts differ between consulates.

El Paso (Permanent Residency) and Washington, DC (both residency types) publish their requirements in Mexican pesos. Their original peso amounts are in the `_original_mxn` columns, and the US dollar amounts are conversions by ResidencyMexico at the exchange rate around 29 December 2026. The consular officer converts at the official rate on the day of the appointment.

Permanent Residency based on income or savings is generally for retirees and pensioners, and its income requirement generally refers to pension income. Depending on the consulate, a dependent amount may apply only to family-unity or family-reunification applications. See `official_notes`.

On 29 December 2026, the figures and provenance for San Diego, Calgary, London, El Paso and Houston were compared with their live consulate pages on ResidencyMexico, and the numbers matched after allowing for rounding on those pages.

## Files and exclusions

- `official-consulate-requirements.csv` contains one row per official income or
  savings figure, in the original currency, and excludes dependent amounts. It
  follows the same layout as the August 2026 release.
- The one-row-per-consulate files also include four dependent amounts published
  by Las Vegas, London, San Diego and San Francisco. These are not necessarily
  an automatic add-on to every economic-solvency application.
- Only `mexico-consulate-residency-requirements-2026.csv` and the corresponding
  JSON include ResidencyMexico formula estimates, in columns beginning with
  `residencymexico_estimate_`. Estimated dependent amounts are not included.
- Third-party comparisons and unverified values are excluded from every figure
  column.
- A blank field means not included, never zero.

## Interpretation

`monthly_income` means the recurring monthly amount requested for the stated
look-back period. For Permanent Residency, this commonly means pension income
and does not remove the category's retirement or other eligibility conditions.

`savings_balance` means the balance that the source asks the applicant to
maintain or demonstrate across the stated number of months. Source wording
varies between average balance, monthly balance, investments, savings, and bank
accounts; users should read the linked source before relying on the number.

## Verification and changes

Each official figure carries the date ResidencyMexico last checked its source.
In the one-row-per-figure official CSV, values are transcribed without conversion
and retain the currency used by the consulate. In the one-row-per-consulate
files, amounts published in pesos also have a converted US dollar value, as
described above.

On 29 December 2026, an automated check also found every official figure in the
summary section of its corresponding live ResidencyMexico consulate page, across
all 66 pages. This check compared the export with ResidencyMexico's own pages;
it was not a new check of every consulate source.

Corrections are recorded in `CHANGELOG.md` and credited when a contributor
identifies them. Previous release folders are preserved unchanged.

Contact: hello@residencymexico.com
