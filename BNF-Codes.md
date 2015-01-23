## Code Breakdown

A BNF code looks something like this: `0212000Y0BBADAH`. It specifies a chemical, a product (although "producer" seems more correct), a form (strength and formulation) and a link to any equivalent generic prescription. Most are 15 characters long but there are some short codes that do not correspond to BNF chapters and don't match the following description. They are mostly "dressings and appliances" rather than chemical prescriptions so cannot have generic versions.

The documentation says:

> Characters 
> 1 & 2 show the BNF Chapter,
> 3 & 4 show the BNF Section,
> 5 & 6 show the BNF paragraph,
> 7 shows the BNF sub-paragraph and
> 8 & 9 show the Chemical Substance.
> 10 & 11 show the Product
> 12 & 13 show the Strength and Formulation
> 14 & 15 show the equivalent 

> The „equivalent‟ is defined as follows .  If the presentation is a
> generic, the 14 th and 15 th character will be the same as the 12 th
> and 13 th character.  Where the product is a brand the 14 th and 15 th
> digit will match that of the generic equivalent, unless the brand does
> not have a generic equivalent in which case A0 will be used .

But the converse isn't true: if 14+15 = 12+13 that doesn't mean the presentation is generic. Example - Zocor is branded simvastatin, but the code for Zocor has 14+15=12+13="AA" here:

    0212000Y0BBAAAA Zocor_Tab 10mg
    0212000Y0AAAAAA Simvastatin_Tab 10mg

I think that codes in position 10+11 are AA for generic, otherwise its branded. To get the equivalent generic for a branded medicine, replace 10+11 with AA, and replace 12+13 with 14+15.

So for this preparation of Zocor:

    0212000Y0BBADAH Zocor_Tab 80mg

Here 14+15 is AH, so replace 10+11 with AA and 12+13 with AH: `0212000Y0 + AA + AHAH` to give `0212000Y0AAAHAH`, which is:

    0212000Y0AAAHAH Simvastatin_Tab 80mg

## Codes in a Database

When storing these in a database, how should we break them down?

I suggest (using substr(x,i,n) as substring starting at i of length n, and || as string concatenation) the following database columns:

 * store the full code as `bnfcode`
 * store substr(code, 1, 9) as `chemical`
 * store substr(code, 10,2) as `product`
 * store substr(code, 10,2) = 'AA' as `generic`, a boolean TRUE/FALSE value
 * store chemical||"AA"||substr(code,14,2)||substr(code,14,2) as `equivalent` - this is the equivalent generic preparation. It will be identical to `bnfcode` for generic items.

Any database of individual prescriptions only needs to store the `bnfcode`, and other properties can be obtained from a lookup table like this: 

    #  |bnfcode        |bnfname         |chemical |generic|form|equivalent     
    ---+---------------+----------------+---------+-------+----+---------------
    1  |0401020K0AAAHAH|Diazepam_Tab 2mg|0401020K0|1      |AH  |0401020K0AAAHAH
    2  |0401020K0AAAIAI|Diazepam_Tab 5mg|0401020K0|1      |AI  |0401020K0AAAIAI
    3  |0401020K0AAAJAJ|Diazepam_Tab 10m|0401020K0|1      |AJ  |0401020K0AAAJAJ
    4  |0407020B0AAADAD|Buprenorphine_Ta|0407020B0|1      |AD  |0407020B0AAADAD

## Finding generics from branded

The following SQL will take a lookup table as above and produce a table of branded preparations with matching generics, with the generic field empty if no generic exists:

     SELECT Branded.bnfcode , Branded.bnfname , 
            Generic.bnfcode as generic_code, Generic.bnfname as generic_name 
            FROM gtable AS Branded 
            LEFT JOIN gtable AS Generic 
            ON Branded.equivalent = Generic.bnfcode
            WHERE substr(Branded.bnfcode,10,2)<>'AA'

sample output:

    # |bnfcode        |bnfname         |generic_code   |generic_name    
    --+---------------+----------------+---------------+----------------
    1 |0410030A0BBACAE|Subutex_Tab Subl|0410030A0AAAEAE|Buprenorphine_Ta
    2 |1103010H0BBAAAA|Fucithalmic_Visc|               |                
    3 |0106040M0BBAAAA|Movicol_Pdr Sach|               |                
    4 |1203010E0BBABAB|Difflam_P/Spy 0.|               |                
    5 |21240000120    |Almus Sod Chlor |               |                

Note this is being done in a simple SQLite database engine with a tiny subset of the data. The precise SQL may vary according to the DB being used, and indexes should be created on tables to improve lookup speed.
