# Release source notes

All official figures in this release have a source URL on the Mexican
government's `consulmex.sre.gob.mx` domain. Each row records its own source and
review date.

## Coverage by consulate

- **Full coverage:** Calgary, Leamington, Montreal, Vancouver, London, Del Rio,
  Denver, Las Vegas, New Brunswick, New York, Orlando, San Diego, San Francisco
  and Washington, DC have official figures for all four main income and savings
  fields.
- **El Paso:** only Permanent Residency figures are official. The Permanent
  Resident Visa sheet was recorded on 1 October 2026; the recorded source URL is
  the consulate's home page because the site blocks some automated requests.
- **Philadelphia and Portland:** only Temporary Residency figures are official.
- **San Diego:** the updated Temporary Residency figures come from the consulate's
  April 2026 sheet, which supersedes the January 2026 sheet used in August.
- **New York:** the Permanent Residency figures now come from the consulate's
  2026 Spanish sheet, which supersedes the older English sheet used in August.
- **Other consulates:** 45 have only ResidencyMexico formula estimates in separate
  estimate columns, and 4 (Boise, Phoenix, Presidio and Tucson) have no included
  figures.

## Currency

El Paso and Washington, DC publish six official figures in Mexican pesos.
`official-consulate-requirements.csv` stores the original peso amounts. The
one-row-per-consulate files store ResidencyMexico's US dollar conversions at the
exchange rate around 29 December 2026 (19.9064 MXN per USD), with the original
peso amounts in the `_original_mxn` columns. The consular officer converts at the
official rate on the day of the appointment.

## Dependents

The one-row-per-consulate files include official dependent amounts for Las Vegas,
London, San Diego and San Francisco. Calgary's ResidencyMexico page also displays
a dependent amount, but that amount is a formula estimate and is excluded. In
Las Vegas, San Diego and San Francisco, the dependent figure is a family-unity or
family-reunification amount and is not necessarily added to every application.

## Limitations

London's four main figures come from the consulate's
[equivalency chart](https://consulmex.sre.gob.mx/reinounido/images/2022/Equivalencechart.pdf),
which describes its pound amounts as estimated equivalences based on the UMA from
1 February 2026. No source title was recorded for those four figures.

Review dates differ by figure; the dataset export date does not mean every source
was rechecked on that day. Permanent Residency values do not establish
eligibility. The linked sources commonly restrict this route to retirees or
pensioners and other qualifying categories.
