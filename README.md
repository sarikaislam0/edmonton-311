# SQL Analysis of Edmonton 311 Requests
SQL analysis of Edmonton 311 service requests: seasonal demand, neighbourhood patterns, and how residents contact the city, using DuckDB and and City of Edmonton open data. 

## Overview 
This project analyzes Edmonton's 311 service request data to understand when residents request service, where the requests come from and how they request the service. 

## Questions
1. How does demand for each service category change across the year?
2. Which neighbourhoods generate the most requests of each type?
3. How do residents contact 311 (phone, mobile app, other), and does this differ by category?

## Data
- **311 Requests**, City of Edmonton Open Data Portal. Contains the current year and the previous two years.
- Years analyzed: 2024-2025
- Website: https://data.edmonton.ca/City-Administration/311-Requests/q7ua-agfg/data_preview

## Tools
- DuckDB (SQL)

## Method
- Pulled the data through the portal's API, selecting only the columns
  needed to keep downloads small.
- Cleaned category names (collapsed repeated spaces).
- Counted requests per neighbourhood within each category.
- Used `arg_max` to pick the neighbourhood with the most requests in each
  category.

## Key findings
- Which categories peak in each month?
```sql
CREATE OR REPLACE TABLE requests AS
SELECT
  CAST(year AS INTEGER) AS year, -- make year a whole number
  CAST(month_number AS INTEGER) AS month_number, -- 1 = January ... 12 = December
  trim(regexp_replace(service_category, '\s+', ' ', 'g')) AS category -- tidy repeated spaces in names
FROM
  read_csv(
    'https://data.edmonton.ca/resource/q7ua-agfg.csv?$select=year,month_number,service_category&$where=year%20in(2024,2025)&$limit=3000000'
  );
```
```sql
-- total requests per category per month
SELECT
  category,
  month_number,
  COUNT(*) AS total
FROM
  requests
GROUP BY
  1,
  2
ORDER BY
  1,
  2;
  ```
  ```sql
  SELECT
  category,
  MAX(total) AS max_requests,
  arg_max(month_number, total) AS peak_month -- arg_max(a,b) returns the corresponding value of a from the row where b is the max
FROM
  (
    SELECT
      category,
      month_number,
      COUNT(*) AS total
    FROM
      requests
    GROUP BY
      1,
      2
  )
GROUP BY
  category
ORDER BY
  max_requests DESC;
```

```sql
SELECT
  CASE
    WHEN peak_month IN (12, 1, 2) THEN 'Winter'
    WHEN peak_month IN (3, 4, 5) THEN 'Spring'
    WHEN peak_month IN (6, 7, 8) THEN 'Summer'
    WHEN peak_month IN (9, 10, 11) THEN 'Fall'
  END AS peak_season,
  COUNT(*) AS num_categories,
  list(category) AS categories
FROM
  (
    SELECT
      category,
      arg_max(month_number, total) AS peak_month
    FROM
      (
        SELECT
          category,
          month_number,
          COUNT(*) AS total
        FROM
          requests
        GROUP BY
          1,
          2
      )
    GROUP BY
      1
  )
GROUP BY
  1
ORDER BY
  2 DESC;
```
| Season | Number of Categories | Categories |
|:---:|:---:|---|
|Summer|	84	|Monthly Payment Plan, City Council Comments, Tax Account - Inquiries/Requests, Picnic Sites, Neighbourhood Renewal, Great Neighbourhoods, Maintenance - Plumbing, Facilities, Cemeteries, Project Management, City Council Call Transfer, Parking, Refund Request/Inquiry, General Inquiry, Collection and Disposal Services-Garbage, Found Pets, Maintenance - ETS, Maintenance - Road Services and Repairs, Inspection/Permit Queries, Pests - Non Insect, Horticulture, Follow Up, Bike Lanes, Recreation and Leisure Centres, Private Parking Complaints, Zoning Bylaw Compliance, Programs - Residential, Pests - Tree, Plumbing and Gas Safety Code Compliance, Permits - Fuel Tanks, Turf, Parks and Playgrounds, Golf Courses, Animal Complaints, Maintenance - Parks, Beautification, Pruning, Open 311, Permits - Parking, Programs and Events, Programs - ETS, Non Profit Housing, Events, Maintenance - Auxillary, Bylaw Complaints, Provincial Legislations, Maintenance - Parking Lot, City Hall, Permits - Road Use, Assessment - Industrial, Tax Exemption, Valley Zoo, Maintenance - Sidewalk/Concrete, Animal Pick Up Request, Facility Bookings and Rentals, Inspections - Electrical, Bees/Wasps, Maintenance - Facilities, FOIP, Vegetation Management, Maintenance - Trails, Email, Maintenance - Playgrounds, Pests - Insect, Footbridges, Public Involvement, Stadiums and Sportsfields, Stormwater Utility and Flood Proofing, General Information, Trees, Utilities, Fort Edmonton Park, Lost Pets, General Lot Grading, Broken Branch, Provincial Government, Right of Way, Fire Safety and Prevention, Maintenance - Site Furnishings, Commendations and Complaints, Request Copy of Tax Notice, Census, Open Spaces, Arena and Outdoor Skating|
|Fall	|48|	Inspections - Mechanical, HVAC Safety Code Compliance, Fare Products, eServices, Heathcare, Prince of Wales Armouries, Permits - Electrical, Public Parking Complaints, LRT Construction, City Elections, Transportation, Garbage Collection, Operator Conduct, Inspections - Plumbing and Gas, Commendations/Complaints, Maintenance - Road Bridges, Programs - Educational, Programs - Benchmark, Info - LRT Projects, Future Use, Grievance/Commendations, Off Schedule, Traps, City Owned Housing, Programs - Community, Encampments, Lost and Found, Permits - Heating and Ventilation, Crowded/Pass-Up, Unsafe Operation, Permits - Plumbing and Gas, Indigenous Relations, Billing, Mechanical - Permits and Inspections, Maintenance - Open Space Structures, Park Signs, Permits - Fire Safety, Traffic Signals and Street Lights, Inspections - Building, Designated Industrial Properties, Infill, Policy and Directives, Litter, Traffic Safety, Street Signs, DATS, Detours and Road Closures, Troubleshooting|
|Spring|	39	|Programs - Recreational, Secondary Suite, Commercial Trucks, Commercial Property, Street Cleaning, Permits - Building, Federal Government, Programs - Environmental, Public Library, John Janzen Nature Centre, Electrical Safety Code Compliance, Graffiti, Potholes, Off Leash Information, Corporate Services, Commemorative Tree Planting, Derelict Buildings, Risk Management, Learning Resources, Urban Planning, Operations, 'Agencies, Boards, Commissions', Parking Services, Online Licensing Troubleshooting, Maintenance - Sportsfields, Assessment - Leased, Maintenance - Graffiti, Permits - Development, City Council Info Provided, River Valley Trails, Maintenance - Shared Use Paths, Pavement Markings, Shelter/Stop Request, Client and Vendor Services, New Arrivals Info Center, Collection and Disposal Services, Licensing, Safety Code Compliance, Assessment - Business|
|Winter	|19|	Safety and Security, Traffic Management Centre, Service Centre, Bylaw Ticket Administration, Maintenance - Snow and Ice, Assessment - Information and Requests, Park and River Valley Activities, River Valley Activities, Muttart Conservatory, Assessment - Commercial, Wildlife, Maintenance - Bike Infrastructure, Routes and Schedules, Energy and Environment, Assessment - Residential, NULL, Technology, Waste Customer Support, Assessment - Land|


- Top 20 Categories and their Busiest Neighbourhoods
```sql
CREATE OR REPLACE TABLE requests_hood AS
SELECT
  CAST(year AS INTEGER) AS year,                                        -- year of the request
  CAST(neighbourhood_id AS INTEGER) AS neighbourhood_id,                -- numeric ID, safest thing to join on
  neighbourhood,                                                        -- neighbourhood name
  trim(regexp_replace(service_category, '\s+', ' ', 'g')) AS category   -- tidy repeated spaces
FROM read_csv('https://data.edmonton.ca/resource/q7ua-agfg.csv?$select=year,neighbourhood_id,neighbourhood,service_category&$where=year%20in(2024,2025)%20AND%20neighbourhood_id%20IS%20NOT%20NULL&$limit=3000000');

SELECT COUNT(*) AS row_count FROM requests_hood;

```
```sql
WITH hood_requests AS (
  SELECT
    neighbourhood,
    category,
    COUNT(*) AS requests -- requests per neighbourhood per category
  FROM requests_hood
  GROUP BY category, neighbourhood
)
SELECT
  category,
  arg_max(neighbourhood, requests) AS top_neighbourhood, -- the neighbourhood with the most requests
  MAX(requests) AS top_requests -- the number of requests the neighbourhood had
FROM hood_requests
GROUP BY category
ORDER BY top_requests DESC;
```

| Rank | Category | Top neighbourhood | Requests |
|-----:|----------|-------------------|---------:|
| 1 | Bylaw Complaints | DOWNTOWN | 2,940 |
| 2 | Public Parking Complaints | LAUREL | 2,460 |
| 3 | General Inquiry | DOWNTOWN | 1,771 |
| 4 | Litter | DOWNTOWN | 1,760 |
| 5 | Collection and Disposal Services | CHAPPELLE | 1,433 |
| 6 | Graffiti | DOWNTOWN | 888 |
| 7 | Private Parking Complaints | SPRUCE AVENUE | 784 |
| 8 | Monthly Payment Plan | CHAPPELLE | 723 |
| 9 | General Information | DOWNTOWN | 720 |
| 10 | Maintenance - ETS | DOWNTOWN | 670 |
| 11 | Encampments | DOWNTOWN | 658 |
| 12 | Neighbourhood Renewal | OTTEWELL | 545 |
| 13 | Street Signs | DOWNTOWN | 503 |
| 14 | Open 311 | DOWNTOWN | 486 |
| 15 | Traffic Signals and Street Lights | DOWNTOWN | 459 |
| 16 | Tax Account - Inquiries/Requests | CHAPPELLE | 454 |
| 17 | Collection and Disposal Services-Garbage | DOWNTOWN | 414 |
| 18 | Maintenance - Snow and Ice | LAUREL | 353 |
| 19 | Commendations/Complaints | DOWNTOWN | 338 |
| 20 | Potholes | DOWNTOWN | 326 |

- Busiest Years
```sql
CREATE OR REPLACE TABLE requests_all AS
SELECT
  CAST(year AS INTEGER) AS year,                                        -- year of the request
  CAST(month_number AS INTEGER) AS month_number,                        -- 1 = January ... 12 = December
  trim(regexp_replace(service_category, '\s+', ' ', 'g')) AS category   -- tidy repeated spaces
FROM read_csv('https://data.edmonton.ca/resource/q7ua-agfg.csv?$select=year,month_number,service_category&$limit=3000000');

SELECT year, COUNT(*) AS requests FROM requests_all GROUP BY 1 ORDER BY 1;
```

|Year|	Number of Requests|
|:---:|:---:|
|2023	|910135|
|2024|	894440|
|2025|	419417|
|2026|	776008|
