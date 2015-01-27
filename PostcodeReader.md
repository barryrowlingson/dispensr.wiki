## Postcode Reader

All we need from the postcode file is the ability to look up the coordinates
of a given postcode, or return a default value if the postcode is not found.

This is provided in the `postcodes.py` file:

```
import postcodes
pclookup = postcodes.read_postcodes("/path/to/pcxy.txt")
pclookup["LA14YF"]
```

Postcodes must be in standard form, use the `fix_postcode` function to do that:

```
pclookup[postcodes.fix_postcode("LA1 4YF")]
```




