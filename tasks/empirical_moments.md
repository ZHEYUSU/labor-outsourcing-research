# Empirical Moments

I located and combined OECD, Eurostat, CompNet, and panel data to construct empirical inputs for model calibration.

## Measures constructed

| Measure | Construction |
|---|---|
| Average firm size | Persons employed divided by enterprise count. |
| Employment share by firm size | Employment in selected size classes divided by total employment. |
| Enterprise share by firm size | Enterprise counts in selected classes divided by total enterprises. |
| Entry and exit rates | Enterprise births or deaths divided by active enterprises. |
| Average employment at entry | Employment in new enterprises divided by enterprise births. |
| Provider value added relative to payroll | Provider value added divided by reconstructed provider payroll. |

## Measurement decisions

I kept employment-weighted measures separate from enterprise-weighted measures and distinguished employees from persons employed. For provider payroll, I multiplied labour cost per person by persons employed within each sector, then summed the sector amounts. I converted value added to the matching monetary scale before calculating the ratio.

## Outcome and limitations

The resulting country-level table assembles the empirical moments used to inform calibration. Inputs differ in reference year and source population, so the table is not a same-year description of every firm characteristic. Some aggregations ignore missing cells and some readers rely on worksheet positions; completeness still requires checking against the selected source releases.

My contribution covers finding data and constructing empirical moments. Model solution and parameter estimation are outside this work.
