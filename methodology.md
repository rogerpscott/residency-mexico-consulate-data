# Methodology

## Inclusion rule

A figure is included only when all of the following are present:

1. A monetary amount published by the named Mexican consulate or another SRE
   page under `consulmex.sre.gob.mx`.
2. A direct source URL supporting that particular visa type and evidence route.
3. A recorded verification date.
4. Enough context to distinguish monthly income from a maintained savings or
   investment balance.

Provenance is assigned per figure. A Temporary Residency page does not support
a Permanent Residency figure merely because both values belong to the same
consulate.

## Exclusions

The release excludes:

- amounts calculated from the federal UMA formula;
- values copied from third-party comparison charts;
- values whose saved source does not support that individual field;
- dependent amounts, because published family-unity amounts do not consistently
  mean an automatic add-on to every economic-solvency application; and
- any blank field. Blank means not included, never zero.

ResidencyMexico may display excluded values elsewhere as clearly labelled
planning estimates. They do not become official-source release rows.

## Interpretation

`monthly_income` means the recurring monthly amount requested for the stated
look-back period. For Permanent Residency, this commonly means pension income
and does not remove the category's retirement or other eligibility conditions.

`savings_balance` means the balance that the source asks the applicant to
maintain or demonstrate across the stated number of months. Source wording
varies between average balance, monthly balance, investments, savings, and bank
accounts; users should read the linked source before relying on the number.

## Verification

Sources were checked manually on the `verified_at` date. Values are transcribed
without conversion and retain the currency used by the consulate. Corrections
are recorded in `CHANGELOG.md` and credited when a contributor identifies them.

Contact: hello@residencymexico.com
