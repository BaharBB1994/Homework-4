Flights Report
================
Bahar
2025-09-28

``` r
#install.packages("RMariaDB")
library(RMariaDB)
```

``` r
#install.packages("cli")
library(cli)
library(dplyr)  
```

    ## Warning: package 'dplyr' was built under R version 4.2.3

    ## 
    ## Attaching package: 'dplyr'

    ## The following objects are masked from 'package:stats':
    ## 
    ##     filter, lag

    ## The following objects are masked from 'package:base':
    ## 
    ##     intersect, setdiff, setequal, union

2.How many rows are available in the Measurements table of the Smith
College Wideband Auditory Immittance database?

``` r
library(RMariaDB)
con <- dbConnect(
  MariaDB(), host = "scidb.smith.edu",
  user = "waiuser", password = "smith_waiDB", 
  dbname = "wai"
)
Measurements <- tbl(con, "Measurements")
Measurements %>% count()
```

    ## # Source:   SQL [1 x 1]
    ## # Database: mysql  [waiuser@scidb.smith.edu:3306/wai]
    ##         n
    ##   <int64>
    ## 1 5052304

or

``` r
n_rows <- Measurements %>% summarise(total = n())
n_rows
```

    ## # Source:   SQL [1 x 1]
    ## # Database: mysql  [waiuser@scidb.smith.edu:3306/wai]
    ##     total
    ##   <int64>
    ## 1 5052304

or

``` r
dbGetQuery(con, "SELECT COUNT(*) AS n FROM Measurements;")
```

    ##         n
    ## 1 5052304

3.Identify what years of data are available in the flights table of the
airlines database.

``` r
library(tidyverse)
```

    ## Warning: package 'tidyverse' was built under R version 4.2.3

    ## Warning: package 'ggplot2' was built under R version 4.2.3

    ## Warning: package 'tibble' was built under R version 4.2.3

    ## Warning: package 'readr' was built under R version 4.2.3

    ## Warning: package 'stringr' was built under R version 4.2.3

    ## Warning: package 'forcats' was built under R version 4.2.3

    ## Warning: package 'lubridate' was built under R version 4.2.3

    ## ── Attaching core tidyverse packages ──────────────────────── tidyverse 2.0.0 ──
    ## ✔ forcats   1.0.0     ✔ readr     2.1.5
    ## ✔ ggplot2   3.5.1     ✔ stringr   1.5.1
    ## ✔ lubridate 1.9.3     ✔ tibble    3.2.1
    ## ✔ purrr     1.0.1     ✔ tidyr     1.3.0
    ## ── Conflicts ────────────────────────────────────────── tidyverse_conflicts() ──
    ## ✖ dplyr::filter() masks stats::filter()
    ## ✖ dplyr::lag()    masks stats::lag()
    ## ℹ Use the conflicted package (<http://conflicted.r-lib.org/>) to force all conflicts to become errors

``` r
library(mdsr)
library(RMariaDB)
con <- dbConnect_scidb("airlines")
db <- mdsr::dbConnect_scidb("airlines")
flights <- tbl(db, "flights")
dbGetQuery(con, "SELECT MIN(year), MAX(year) FROM flights;")
```

    ##   MIN(year) MAX(year)
    ## 1      2013      2015

4.Use the dbConnect_scidb function to connect to the airlines database
to answer the following problem.

``` r
db <- mdsr::dbConnect_scidb("airlines")
flights <- tbl(db, "flights")
carriers <- tbl(db, "carriers")
```

4.1How many domestic flights flew into Dallas-Fort Worth (DFW) on May
14, 2015?

``` r
dbGetQuery(con, "
SELECT COUNT(*) AS n
FROM flights
WHERE year = 2015 AND month = 5 AND day = 14
  AND dest = 'DFW';
")
```

    ##     n
    ## 1 737

4.2 Of all the destinations from Chicago O’Hare (ORD), which were the
most common in 2015?

``` r
dbGetQuery(con, "
SELECT dest, COUNT(*) AS numFlights
FROM flights
WHERE year = 2015 AND origin = 'ORD'
GROUP BY dest
ORDER BY numFlights DESC
LIMIT 10;
")
```

    ##    dest numFlights
    ## 1   LGA      10492
    ## 2   LAX       8720
    ## 3   DFW       8384
    ## 4   SFO       8156
    ## 5   BOS       7240
    ## 6   ATL       7104
    ## 7   MSP       6955
    ## 8   DCA       6495
    ## 9   DEN       6120
    ## 10  MKE       5274

4.3 Which airport had the highest average arrival delay time in 2015?

``` r
dbGetQuery(con, "
SELECT dest, AVG(arr_delay) AS avg_delay
FROM flights
WHERE year = 2015
GROUP BY dest
ORDER BY avg_delay DESC
LIMIT 1;
")
```

    ##   dest avg_delay
    ## 1  STC    21.622

4.4How many domestic flights came into or flew out of Bradley Airport
(BDL) in 2015?

``` r
dbGetQuery(con, "
SELECT COUNT(*) AS n
FROM flights
WHERE year = 2015
  AND (origin = 'BDL' OR dest = 'BDL');
")
```

    ##       n
    ## 1 41025

4.5 List the airline and flight number for all flights between LAX and
JFK on September 26th, 2015.

``` r
dbGetQuery(con, "
SELECT carrier, flight
FROM flights
WHERE year = 2015 AND month = 9 AND day = 26
  AND ((origin = 'LAX' AND dest = 'JFK')
    OR (origin = 'JFK' AND dest = 'LAX'))
    LIMIT 10;
")
```

    ##    carrier flight
    ## 1       UA    441
    ## 2       B6     24
    ## 3       VX    399
    ## 4       DL   1908
    ## 5       B6     23
    ## 6       AA    118
    ## 7       DL    476
    ## 8       VX    404
    ## 9       AA     34
    ## 10      AA     33

Wideband acoustic immittance (WAI) is an area of biomedical research
that strives to develop WAI measurements as noninvasive auditory
diagnostic tools. WAI measurements are reported in many related formats,
including absorbance, admittance, impedance, power reflectance, and
pressure reflectance. More information can be found about this public
facing WAI database at
<http://www.science.smith.edu/wai-database/home/about>.

``` r
library(RMariaDB)
db <- dbConnect(
  MariaDB(), 
  user = "waiuser", 
  password = "smith_waiDB", 
  host = "scidb.smith.edu", 
  dbname = "wai"
)
```

5.a How many female subjects are there in total across all studies?

``` r
dbGetQuery(db, "
SELECT COUNT(DISTINCT Identifier) AS num_females
FROM Subjects
WHERE Sex = 'F';
")
```

    ##   num_females
    ## 1           0

5.b Find the average absorbance for participants for each study, ordered
by highest to lowest value.

``` r
dbGetQuery(db, "
SELECT SubjectNumber, AVG(Absorbance) AS avg_absorbance
FROM Measurements
GROUP BY SubjectNumber
ORDER BY avg_absorbance DESC
LIMIT 10;
")
```

    ##    SubjectNumber avg_absorbance
    ## 1            804      0.9616545
    ## 2           1563      0.9344136
    ## 3           2092      0.9317409
    ## 4           1609      0.9301364
    ## 5           1646      0.9294136
    ## 6           1928      0.9264091
    ## 7         322023      0.9249750
    ## 8           1980      0.9130364
    ## 9           1627      0.9106727
    ## 10          1823      0.9090727

5.c Write a query to count all the measurements with a calculated
absorbance of less than 0.

``` r
dbGetQuery(db, "
SELECT COUNT(*) AS num_negative
FROM Measurements
WHERE absorbance < 0;
")
```

    ##   num_negative
    ## 1        28694

6.  The following open-ended question may require more than one query
    and a thoughtful response. Based on data from 2013 only, and
    assuming that transportation to the airport is not an issue, would
    you rather fly out of JFK, LaGuardia (LGA), or Newark (EWR)? Why or
    why not? Use the dbConnect_scidb function to connect to the airlines
    database.

``` r
dbGetQuery(con, "
SELECT origin, COUNT(*) AS numFlights, AVG(dep_delay) AS avg_dep_delay,
       AVG(arr_delay) AS avg_arr_delay
FROM flights
WHERE year = 2013 AND origin IN ('JFK', 'LGA', 'EWR')
GROUP BY origin;
")
```

    ##   origin numFlights avg_dep_delay avg_arr_delay
    ## 1    EWR     120835       14.7030        8.8276
    ## 2    JFK     111279       11.9094        5.4417
    ## 3    LGA     104662       10.0352        5.5889

well, based on the above table, I think EWR is the worse one to choose
because it has the highest delay in both departure and arrival.
comparing JFK and LGA, I would prefer LGA beacuse it has less departure
delay and the diffrence in arrival delay between LGA and JFK is 0.1 min
which is not that large. so I think the my choice is LGA then JFK and
then EWR. Also, Number of flights from EWR is larger than JFK and JFK is
larger than LGA so there could be more destination to fly to from EWR to
JFK.

``` r
dbGetQuery(con, "
SELECT origin, COUNT(*) AS numExclusiveDest
FROM (
    SELECT dest, origin
    FROM flights
    WHERE year = 2013 AND origin IN ('JFK','LGA','EWR')
    GROUP BY dest, origin
    HAVING COUNT(DISTINCT origin) = 1
) AS exclusive
GROUP BY origin;
")
```

    ##   origin numExclusiveDest
    ## 1    EWR               86
    ## 2    JFK               70
    ## 3    LGA               68

As you see there are 86 destination that is exclusively for EWR and then
JFK and then LGA so I guess my answer would depend on where I am going
too, the below code show us the list of these destinations:

``` r
dbGetQuery(con, "
SELECT origin, dest
FROM flights
WHERE year = 2013 AND origin IN ('JFK','LGA','EWR')
GROUP BY origin, dest
HAVING COUNT(DISTINCT origin) = 1
ORDER BY origin, dest
LIMIT 10;
")
```

    ##    origin dest
    ## 1     EWR  ALB
    ## 2     EWR  ANC
    ## 3     EWR  ATL
    ## 4     EWR  AUS
    ## 5     EWR  AVL
    ## 6     EWR  BDL
    ## 7     EWR  BNA
    ## 8     EWR  BOS
    ## 9     EWR  BQN
    ## 10    EWR  BTV
