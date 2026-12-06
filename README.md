# NYC Taxi Operations Analysis

Exploratory analysis of 22,699 New York City yellow taxi trips from 2017, using Python and pandas, to check data quality and find payment, tipping and vendor patterns.

## Key findings

| Area | Finding |
| --- | --- |
| Data overview | 22,699 trips and 18 columns, with no missing values |
| Data quality | Several trips have negative totals (likely refunds, disputes or voided trips), and one trip shows a total of $1,200.29, far above typical fares |
| Tips | Credit card trips average $2.73 in tips. Cash tips are not recorded, so tip analysis uses credit card trips only |
| Vendors | Vendor 2 recorded more trips than Vendor 1 (12,626 vs 10,073), but average totals are nearly identical (about $16.30) |
| Passenger count | Among credit card trips, average tips range only from about $2.61 to $2.83 by passenger count |

## Next steps

The most useful variables for a fare prediction model are trip_distance and total_amount. Planned additions: converting pickup and dropoff times to datetime, finding peak hours and days, cleaning invalid records, and adding charts.

## Tools

Python, pandas, NumPy, Google Colab

## Data

A sample of the NYC Taxi and Limousine Commission 2017 Yellow Taxi Trip Data (NYC Open Data), provided in the Google Advanced Data Analytics certificate on Coursera. The analysis and write-up are my own.
