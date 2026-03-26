Power Query ETL Structure for Route Profitability Analysis



This pipeline ingests the fuel\_purchases, loads, routes, and trips CSV files and produces a route-level profitability summary, including total revenue, fuel cost, profit, and efficiency metrics such as profit per mile and profit per engine hour, derived from trip-level data. The workflow is implemented in Excel using Power Query, with a structured transformation pipeline from raw data to final analytical output.



\----Source Queries----



Import one query per CSV:

* fuel\_purchases\_raw
* loads\_raw
* routes\_raw
* trips\_raw



\----Clean and Stage Queries----



fuel\_purchases\_clean
From fuel\_purchases\_raw:

* ensure correct data types
* add year from date\_purchased
* add week from date\_purchased
* merge year and week into year\_week



loads\_clean
From loads\_raw:

* ensure correct data types
* add total\_revenue = revenue + fuel\_surcharge + accessorial\_charges



trips\_clean
From trips\_raw:

* ensure correct data types



routes\_clean
From routes\_raw:

* ensure correct data types



\----Intermediate Queries----



fuel\_price\_by\_week
From fuel\_purchases\_clean:

* group by year\_week with:

  * weekly\_gallons = sum gallons
  * weekly\_cost = sum total\_cost
* weekly\_price\_per\_gallon = weekly\_cost / weekly\_gallons



load\_revenue\_by\_load
From loads\_clean:

* keep only:

  * load\_id
  * route\_id
  * total\_revenue



Note: route\_id is kept here because this will be merged into trips, which does not contain that key.



route\_lookup
From routes\_clean:

* keep only:

  * route\_id
  * origin\_city
  * origin\_state
  * destination\_city
  * destination\_state
* add route\_name = origin\_city + " → " + destination\_city



\----Enriched Trip-Level Model----



trips\_enriched
From trips\_clean:

* merge with load\_revenue\_by\_load on load\_id
* expand route\_id and total\_revenue
* add year from dispatch\_date
* add week from dispatch\_date
* merge year and week into year\_week
* merge with fuel\_price\_by\_week on year\_week
* expand weekly\_price\_per\_gallon
* add fuel\_cost = fuel\_gallons\_used \* weekly\_price\_per\_gallon
* add profit = total\_revenue - total\_fuel\_cost
* add engine\_hours = actual\_duration\_hours + idle\_time\_hours



\----Route-Level Analytical Model----



route\_profitability\_summary
From trips\_enriched:

* group by route\_id with:

  * total\_trips = count rows
  * total\_revenue = sum total\_revenue
  * total\_fuel\_cost = sum total\_fuel\_cost
  * total\_profit = sum profit
  * total\_distance = sum actual\_distance\_miles
  * total\_driving\_hours = sum actual\_duration\_hours
  * total\_idle\_hours = sum idle\_time\_hours
  * total\_engine\_hours = sum engine\_hours
* add profit\_per\_mile = total\_profit / total\_distance
* add profit\_per\_engine\_hour = total\_profit / total\_engine\_hours
* add average\_distance\_per\_trip = total\_distance / total\_trips
* add idle\_ratio = total\_idle\_hours / total\_engine\_hours
* merge with route\_lookup on route\_id
* expand route\_name



Note: merging route\_lookup is for the purpose of ensuring routes have readable identifiers.

