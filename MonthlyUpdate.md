## Monthly Update

Each month the new data is released from HSCIC and can be found listed via the [search catalogue](http://www.hscic.gov.uk/searchcatalogue?q=title:GP+Practice+Prescribing+Data&area=&size=10&sort=Relevance).

Each month contains a gzipped archive which extracts to three files.

 * The GP Addresses file, eg: T201312ADDR+BNFT.CSV
 * The Chemical name file, eg: T201312CHEM+SUBS.CSV
 * The Prescriptions file, eg: T201312PDPI+BNFT.CSV

An update procedure (probably a python script) would do this:

 * Read the postcode data file
 * Read this months GP Address file
 * Read the Prescription data and compute the additional fields as described in the [schema](Schema)

## GP Addresses File

We need this to get the locations for each entry in the Prescriptions file