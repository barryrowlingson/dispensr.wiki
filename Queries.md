## Queries

This is a list of typical queries that the nice web front end 
should be able to construct.

## Selection

Subsetting of the data needs to be done by some aspect of the 
BND code, the coordinates, the month, and the year

### Example clauses

 * `bnf_code LIKE '0205051%'`
 * `bnf_code LIKE '0205%' AND generic`
 * `xgrid > 303285.00 AND xgrid < 356629.0 AND ygrid > 477047.00 AND ygrid < 541491.60`
 * `year = 2014`
 * `month < 4 AND month >10`

## Grouping

Grouping of the returned set should be doable by some aspect
of the code, year, month, generic, and GP practice

### Example clauses

 * `GROUP BY prac_code`
 * `GROUP_BY prac_code, month`
 * `GROUP_BY month`

## Aggregation

Over the groupings, the returned data should sum the cost variables
and the items variable.




