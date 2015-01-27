## GP Address Reader

The GP address file is needed to map GP Practice codes to Postcodes and then to locations.

It needs a GP address file and a postcode lookup object.

```
import gp_reader
import postcodes

pclookup = postcodes.read_postcodes("/path/to/pcxy.txt")
gplookup = gp_reader.read_GP_address("/path/to/TyyyymmADDR BNFT.CSV") 
gplookup["Y02504"]
gplookup["X12345"]
```
