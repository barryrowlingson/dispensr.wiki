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
 * `GROUP BY prac_code, month`
 * `GROUP BY month`

## Aggregation

Over the groupings, the returned data should sum the cost variables
and the items variable.

 * `SUM(items), SUM(nic), SUM(act_cost)`

## Sample Complete Queries

### Total spending on nitrates per year

```
SELECT SUM(items), SUM(nic), SUM(act_cost), year
   FROM "Prescribing Data".prescdata
   WHERE bnf_code LIKE '020601%'
   GROUP BY year
```

This takes about one minute of time to run and returns
two lines:

```
1187560;8382603.58;7782510.74;2013
6419562;37982783.13;35348035.36;2014
```

### Total spending on nitrates per month

Similar to above, but include month and year. This query
also has names for the aggregate values.

```
SELECT SUM(items) as total_items, SUM(nic) as total_nic, 
       SUM(act_cost) as total_cost, year, month
   FROM "Prescribing Data".prescdata
   WHERE bnf_code LIKE '020601%'
   GROUP BY year, month
```

Again this takes about a minute to run.

### Annual total spending on nitrates per GP

```
SELECT SUM(items), SUM(nic), SUM(act_cost), prac_code, year
   FROM "Prescribing Data".prescdata
   WHERE bnf_code LIKE '020601%'
   GROUP BY prac_code, year
```
This takes about a minute to run and returns 17,000 rows.

### Total spending on nitrates broken down by specific drug

``` 
SELECT SUM(items), SUM(nic), SUM(act_cost), bnf_code, year
   FROM "Prescribing Data".prescdata
   WHERE bnf_code LIKE '020601%'
   GROUP BY bnf_code, year
```

This returns 209 rows in one minute.

### Further broken down by generic status

We can repeat that query but add the generic status. This
doesn't add to the time, and returns the same number of rows:

```
SELECT SUM(items), SUM(nic), SUM(act_cost), bnf_code, year
   FROM "Prescribing Data".prescdata
   WHERE bnf_code LIKE '020601%'
   GROUP BY bnf_code, year
```

### Returning codes and names

User might want to return names and codes for a query. For
example, all nitrates by year, including the name and code in
the returned data.

```
SELECT SUM(items), SUM(nic), SUM(act_cost), bnf_code, bnf_name, year
   FROM "Prescribing Data".prescdata
   WHERE bnf_code LIKE '020601%'
   GROUP BY bnf_code, bnf_name, year
```

This takes 145s (over twice the time for the query without `bnf_name`) and 
returns 210 rows (compared to 209) because there is a case where the same `bnf_code` has
had more than one `bnf_name` set.

### Geographic range

Easiest search is within a bounding box. For example, the following is roughly
the box of the Lake District, and takes a minute to run:

```
SELECT SUM(items), SUM(nic), SUM(act_cost), prac_code, year
   FROM "Prescribing Data".prescdata
   WHERE bnf_code LIKE '020601%'
   AND xgrid > 303285.00 AND xgrid < 356629.0 AND ygrid > 477047.00 AND ygrid < 541491.60
   GROUP BY prac_code, year
```

This returns 62 rows in 70 seconds.


If we also want to return the coordinates rather than have to look them up via the
practice code, we can run this:

```
SELECT SUM(items), SUM(nic), SUM(act_cost), prac_code, year, xgrid, ygrid
   FROM "Prescribing Data".prescdata
   WHERE bnf_code LIKE '020601%'
   AND xgrid > 303285.00 AND xgrid < 356629.0 AND ygrid > 477047.00 AND ygrid < 541491.60
   GROUP BY prac_code, year, xgrid, ygrid
```

This returns 63 rows in about one minute, which shows there must be a practice with mulitple 
grid reference records (seems to be `A82053`).
