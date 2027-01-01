# What Is Going Wrong, and Can We See It Coming?
### Flight Delays and Cancellations

## 1. What problem does this solve?

This analysis identifies flights with a higher risk of delays and helps operations teams warn passengers and airline partners before departure.

## 2. What is the business impact?

Late aircraft and airline-related issues make up 72.04% of recorded delay minutes. Airlines can focus on reducing these delays.

Early morning flights have a lower delay rate (8.79%) than evening flights (25.28%). This can help passengers choose flights with a lower risk of delay.

The advisory tool identified 53.22% of delayed flights in the test data. This could help provide correct early warnings for around 6.05 million passenger journeys per month.

Calculation: (121,037 × 150) / 3 = 6,051,850 passenger journeys per month.

This estimate assumes 150 passengers per flight. However, 79.06% of the warnings were false alarms, so the tool needs further improvement before actual use.

## 3. What did you do?

- Cleaned and analysed 5.8 million flight records from 2015.
- Calculated four key performance indicators (KPIs).
- Performed exploratory data analysis and root cause analysis.
- Evaluated eight business hypotheses.
- Built a flight delay advisory tool using historical delay rates and compared its performance with simple baseline rules.
- Created interactive Tableau dashboards to present the findings.

## 4. What are the key findings?

- 18.56% of completed flights were delayed, and 1.54% of scheduled flights were cancelled.
- Delayed flights arrived around 59 minutes late on average.
- Spirit Airlines had the highest overall delay rate of 29.66%.
- June and February had the highest monthly delay rates.
- Evening flights had a higher delay rate (25.28%) than early morning flights (8.79%).
- Late aircraft delays contributed 39.84% of recorded delay minutes.
- Weather caused 54.35% of flight cancellations.
- Spirit Airlines recorded the highest monthly delay rate of 47.28% in June.
- Long-duration flights recovered from departure delays more often (29.29%) than short-duration flights (14.37%).

## 5. What should someone do about it?

- Passengers should prefer early morning flights whenever possible, as they recorded the lowest delay rate of 8.79%.
- Airlines should focus on improving aircraft turnaround times and reducing delays caused by late incoming aircraft.
- Operations teams should closely monitor frequently delayed routes, airports and evening flights.
- The flight-tracking platform should display historical delay rates during flight booking.
- The advisory tool should be improved and tested with recent flight and weather data before sending warnings to passengers.

## Dataset

The dataset contains US flight records from January
to December 2015.

[flight_cleaned Dataset](https://drive.google.com/file/d/1yS25qFSFQW8VKs5z_pj_L2vXkjiBP3K5/view?usp=drive_link)

The cleaned dataset contains 5,819,079 flight records
and is shared through Google Drive due to its large size.

## Tableau Dashboard

[View Tableau Dashboard](https://public.tableau.com/app/profile/insights311/viz/FlightDelaysandCancellations_17986168034630/FlightDelaysCancellations)
