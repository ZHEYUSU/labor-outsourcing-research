# Panel Construction

I built the OECD and additional-country processing pipeline for employment and value-added shares and extended it into country-year panels.

## Source processing

Countries presented different measurement problems. I adapted the processing to the available industry detail, source definitions, and reporting formats.

- **National industry codes:** some countries used their own classifications. I consulted classification mappings and industry descriptions to identify the activities corresponding to ISIC categories, documenting cases where the match remained approximate.
- **Target categories not reported directly:** some countries published broader groups or separate components. I read the national industry definitions and constructed the required groups by adding relevant components or subtracting identifiable out-of-scope activities where the published detail supported it.
- **Suppressed observations:** some sources withheld detailed values. Where suitable parent totals were available, I used them without also counting their component rows. Required components that could not be recovered remained missing in the affected measures.
- **Different coverage:** some sources covered different geographic areas or employment populations. I aligned the numerator and denominator within each source and documented remaining limits to cross-country comparison.
- **Changes across years:** some countries changed classifications or reporting coverage between releases. I adapted industry selections and year coverage rather than assuming that the same code or label always represented the same activities.
- **Different file formats:** some data came in spreadsheets or CSV files, while others required extraction from PDF reports. I developed source-specific readers, including heading-based extraction for recurring tables whose page positions changed.

## Shared calculations and panel updates

I used shared OECD functions for cross-sectional and annual calculations, with checks on units, source keys, and definition eligibility. Broad shares can remain available when detailed definitions cannot be constructed. Where the project permits imputation, the calculation uses observed donor information and records the affected activities.

For panel updates, I defined which cells each source can replace. The writers clear obsolete values, preserve unsupported definitions as missing, and protect observations outside the relevant update scope. Selected accepted reference-year values are retained for continuity.

## Outcome and limitations

The pipeline produces standardized shares and supports updates across sources and years. It does not eliminate differences in employment concepts or historical classifications. Some additional-country aggregates can still contain partial missingness; a valid share range or a match to a retained reference value is insufficient to establish complete source coverage.
