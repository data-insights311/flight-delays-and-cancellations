# Flight Delays and Cancellations
### What Is Going Wrong, and Can We See It Coming?

## 1. What problem does this solve?

This analysis identifies flights with a higher risk of delays and helps operations teams warn passengers and airline partners before departure.

## 2. What is the business impact?

Catching about 53.22% of delayed flights before departure could provide early warnings for approximately 6.05 million passenger journeys per month, assuming an average of 150 passengers per flight.

**Calculation:** (121,037 correctly identified delayed flights × 150 passengers) / 3 months = 6,051,850 passenger journeys per month.

This estimate assumes an average of 150 passengers per flight. The analysis also helps airline partners identify operational problems and prioritize improvements to reduce flight delays.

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
- Longer-duration flights were more likely to recover from departure delays.

## 5. What should someone do about it?

- Passengers should prefer morning flights when possible.
- Airlines should focus on reducing late aircraft delays.
- Operations teams should monitor high-risk airlines, airports, routes and departure times.
- Use the advisory tool to provide early warnings, not confirmed delay predictions.
- Improve the advisory tool using more recent data to reduce false warnings.

## Dataset

The dataset contains US flight records from January
to December 2015.

[flight_cleaned Dataset](https://drive.google.com/file/d/1bbtTVjvQHvR7WSBKSQzfKXSmPeVfvP8b/view?usp=drive_link)

The cleaned dataset contains 5,819,079 flight records
and is shared through Google Drive due to its large size.

## Tableau Dashboard

[View Tableau Dashboard](https://public.tableau.com/app/profile/insights311/viz/FlightDelaysandCancellations_17986168034630/FlightDelaysCancellations)
