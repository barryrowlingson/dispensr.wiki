## Database Schema

To save lots of related table lookups, a lot of information from the associated CSV
files should be merged into the monthly prescription files before storing in the 
database.

 *  `sha` : copied from CSV
 *  `pct` : copied from CSV
 *  `practice` : copied from CSV
 *  `bnfcode` : copied from CSV
 *  `bnfname` : copied from CSV
 *  `chemical_code` : substring 1-9 of `bnfcode`
 *  `chemical_name` : looked up from chemical table
 *  `product` : substring 10/11 of `bnfcode`
 *  `generic` : `true` if `bnfcode` 10/11 substring is "AA"
 *  `equivalent` : `chemical_code` + "AA" + `bnfcode` substring 14/15 + `bnfcode` substring 14/15
 *  `items` : copied from CSV
 *  `nic` : copied from CSV
 *  `act_cost` : copied from CSV
 *  `quantity` : copied from CSV
 *  `period` : copied from CSV
 *  `lat` : got from `practice` code
 *  `long` : got from `practice` code
