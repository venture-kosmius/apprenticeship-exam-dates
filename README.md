# Application dates for US union apprenticeships and civil service exams

Three tables for job seekers, career offices, libraries and anybody who builds something with them. Everything comes from the pages of
the programs and offices themselves; `read_on` is the day we last read each source. Dates change: confirm on the page linked in the row before you go.

| File | What is in it |
|---|---|
| [union-apprenticeship-application-dates.csv](union-apprenticeship-application-dates.csv) | Joint apprenticeship programs in all states: electricians (IBEW and NECA), plumbers and pipefitters (UA), ironworkers, sheet metal workers (SMART), elevator constructors (IUEC). When applications open and close, which aptitude test the program names, what it costs to apply |
| [new-york-state-local-civil-service-exams.csv](new-york-state-local-civil-service-exams.csv) | Exams announced by the county and city civil service offices of New York State outside New York City: last day to apply, exam date, fee, pay, notice |
| [new-york-city-exam-schedule.csv](new-york-city-exam-schedule.csv) | New York City (DCAS) exams that are open or still to come in the fiscal year through June 2027 |

## Columns
`status`: *dated* (opens or is held on `next_date`), *open* (closes on `next_date`), *all year*, *open, no closing date*, *closed, reopening announced*, *closed*, *no dates published*.
`dates` says it in words, with hours and limits. `aptitude_test` is empty where the program does not name one. `kind`: *open to everybody*, *promotion* (only for people already in the service) or *all year*.
Dates are `YYYY-MM-DD`, money in US dollars.

## The same data as pages, updated between versions
- Apprenticeships: https://apprenticetest.com/application-windows (every program has a page of its own, linked in `details`)
- New York State counties: https://cityexamtest.com/ny-civil-service-exam-schedule
- New York City: https://cityexamtest.com/nyc-exam-schedule

Found a mistake or a new date? Write to hello@apprenticetest.com with a link to the program's page.

License: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Credit: apprenticetest.com and cityexamtest.com.
