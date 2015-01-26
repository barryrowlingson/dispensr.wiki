## Monthly Update

Each month the new data is released from HSCIC and can be found listed via the [search catalogue](http://www.hscic.gov.uk/searchcatalogue?q=title:GP+Practice+Prescribing+Data&area=&size=10&sort=Relevance).

Each month contains a gzipped archive which extracts to three files.

 * The GP Addresses file, eg: T201312ADDR+BNFT.CSV
 * The Chemical name file, eg: T201312CHEM+SUBS.CSV
 * The Prescriptions file, eg: T201312PDPI+BNFT.CSV

An update procedure (probably a python script) would do this:

 * Read the postcode data file to create a postcode/location python dictionary
 * Read this months GP Address file, adding the location via postcode lookup to create a practice-code/location python
dictionary.
 * Read the Prescription data and compute the additional fields as described in the [schema](Schema)
 * Add the new data into the PG database

In pseudo-python-code the postcode reader looks like this:

```
def read_postcodes(pcfile):
    location_lookup = dict()
    loop over lines in pcfile:
        postcode = get field from line
        (lat coordinate, lon coordinate) = fields from line
        location_lookup[postcode] = (lat coordinate, lon coordinate)
    return location_lookup
```
 
and the GP Address reader looks like this:

```
def read_GP_address(gpfile, location_lookup)
    gp_lookup = dict()
    loop over lines in gpfile:

        postcode = get field from line

        if location_lookup.has_key(postcode):
          (lat, lon) = location_lookup[postcode]
        else:
          (lat, lon) = (-9999, -9999)

        practice_code = field from line
        gp_lookup[practice_code] = (lat, lon)
    return gp_lookup
```

