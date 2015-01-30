## Monthly Update

Each month the new data is released from HSCIC and can be found listed via the 
[search catalogue](http://www.hscic.gov.uk/searchcatalogue?q=title:GP+Practice+Prescribing+Data&area=&size=10&sort=Relevance).

Each month contains a gzipped archive which extracts to three files (which annoyingly may
have spaces in the filename, or plus signs, and can be either upper or lower case).

 * The GP Addresses file, eg: `T201312ADDR BNFT.CSV`
 * The Chemical name file, eg: `T201312CHEM SUBS.CSV`
 * The Prescriptions file, eg: `T201312PDPI BNFT.CSV`

An update procedure (probably a python script) would do this:

 * Read the chemical data file to create a chemical code/chemical name lookup
 * Read the postcode data file to create a postcode/location lookup
 * Read this months GP Address file, adding the location via postcode lookup to create a practice-code/location python
dictionary.
 * Read the Prescription data and compute the additional fields as described in the [schema](Schema)
 * Add the new data into the PG database

The `prescriptions.py` file does most of the processing and outputs a CSV file ready for import.

## Usage

```
python prescriptions.py <Prescription File> <Address file> <Postcode file> <Chemical file>
```

for example:

```
python prescriptions.py T201406PDPI\ BNFT.CSV T201406ADDR\ BNFT.CSV pcxy.csv T201406CHEM\ SUBS.CSV > T201406P.CSV
```

takes about a minute or two to run, and generates a 1.7Gb file from the 1.4Gb PDPI file because of the extra fields.

Next append `T201406P.CSV` into the database file, then delete it.

It should be possible to use `psycopg` to write the data directly into the database without having to go
via a temporary CSV file. This may or may not be more efficient...

