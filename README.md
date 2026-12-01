# OLA-Data-Analytics-Project
This project details the development and analysis of an interactive 5-page Power BI dashboard and MySQL view layer focusing on OLA ride bookings, cancellations, revenue performance, and customer/driver ratings. The dataset, covering July 1, 2024 to July 30, 2024 (20,407 total bookings), was cleaned, queried in MySQL using 10 standardized analytical views, and modeled in Power BI to track key performance indicators such as total bookings, successful booking value, cancellation rates, ride distances, and fleet-level service ratings. The dashboard provides operations managers, fleet leads, and business analysts with actionable insights to reduce ride cancellations, optimize fleet allocation, and improve rider retention.

Insights and recommendations are provided on the following key areas:

* Category 1: Overall Booking Volume & Status Breakdown
* Category 2: Vehicle Type Performance & Distance Utilization
* Category 3: Revenue & Payment Method Performance
* Category 4: Cancellation Root-Cause Analysis
* Category 5: Driver & Customer Rating Benchmarks

The dataset was queried in MySQL (`queries/final/ola.sql`) and aggregated using Power Query and DAX formulas before being visualized in Power BI, creating a clean, interactive 5-tab user interface (`Overall`, `Vehicle Type`, `Revenue`, `Cancellation`, and `Ratings`).

## Dataset Description
The data model centers on the cleaned OLA ride bookings dataset (`data/processed/`), capturing granular trip records, fare values, payment methods, cancellation reasons, and satisfaction ratings across seven vehicle categories (`Prime Sedan`, `Prime SUV`, `Prime Plus`, `Mini`, `Auto`, `Bike`, and `E-Bike`).

### Tables & Views
* **Bookings Table (`bookings`):** The central table containing transaction-level details for every ride request, including `Booking_ID`, `Date`, `Time`, `Booking_Status`, `Customer_ID`, `Vehicle_Type`, `Pickup_Location`, `Drop_Location`, `Ride_Distance`, `Booking_Value`, `Payment_Method`, `Canceled_Rides_by_Customer`, `Canceled_Rides_by_Driver`, `Incomplete_Rides`, `Incomplete_Rides_Reason`, `Driver_Ratings`, and `Customer_Rating`.
* **SQL Analytical Views (`queries/final/ola.sql`):** Ten production-ready views created in MySQL to standardize business logic before Power BI ingestion:
  * `Successful_Bookings` & `total_successful_ride_value` (filters completed trips and calculates realized gross booking value).
  * `ride_distance_for_each_vehicle` & `Top_5_Customers` (benchmarks fleet distance averages and top repeat riders).
  * `cancelled_rides_by_customers`, `Rides_cancelled_by_Drivers_P_C_Issues`, & `Incomplete_Rides_Reason` (isolates customer cancellations, driver personal/car-related cancellations, and incomplete trip causes).
  * `UPI_Payment`, `Max_Min_Driver_Rating`, & `AVG_Cust_Rating` (tracks UPI adoption, Prime Sedan driver rating extremes, and customer ratings by vehicle type).

### Calculated Measures
* **Total Bookings:** Count of all ride requests (`20,407` bookings between July 1 and July 30, 2024).
* **Succeeded Bookings & Success Booking Value:** Count (`12,652`) and sum of `Booking_Value` (`₹7M`) for completed rides (`Booking_Status = 'Success'`).
* **Cancellation Rate (%):** Proportion of total bookings canceled by drivers or customers (`28.31%`, or `5,735` canceled rides, excluding `2.02K` driver-not-found requests).
* **Avg. & Total Distance Travelled:** Mean and cumulative `Ride_Distance` (km) segmented by `Vehicle_Type` and date.
* **Driver & Customer Ratings:** Dynamic DAX averages evaluating service quality across all seven vehicle categories.

![Overall Dashboard](visuals/01_overall.png)

## Executive Summary

### Overview of Findings
Between July 1, 2024 and July 30, 2024, OLA recorded steady daily booking volume averaging ~670–720 requests per day, generating **₹7M** in successful booking value across **20,407 total bookings**.

* **62.0% Booking Success Rate:** Out of **20,407 total bookings**, **12,652 rides (62.0%)** completed successfully, while **5,735 bookings (28.31%)** were canceled and **2,020 (9.9%)** ended with no driver found.
* **Driver Cancellations Outpace Customer Cancellations:** Drivers canceled **3.65K rides (17.91%)** compared to **2.08K rides (10.2%)** canceled by customers.
* **Cash & UPI Dominate Revenue:** **Cash** generated nearly **₹4M** and **UPI** generated approximately **₹2.8M**, together accounting for over 95% of realized booking revenue.
* **Prime Sedan Leads Revenue; Bike Leads Distance:** **Prime Sedan** generated the highest successful booking value (**₹1.06M**), while **Bike** covered the highest total distance (**48K km**, averaging **25.70 km/ride**).
* **Uniform Service Ratings:** Average driver ratings (**3.99 – 4.01**) and customer ratings (**3.98 – 4.02**) remained highly consistent across all seven vehicle tiers.

### Insights Deep Dive

**Category 1: Overall Booking Volume & Status Breakdown**
* **Daily Ride Volume Stability:** Ride requests fluctuated between **630 and 723 bookings per day** throughout July 2024, peaking around July 24–25 before dipping sharply on July 27.
* **Status Distribution:** Completed rides represent **62%** of all demand (`12.65K`), while non-completed requests (`38%` combined across driver cancellations, customer cancellations, and driver unavailability) highlight substantial recoverable revenue.

**Category 2: Vehicle Type Performance & Distance Utilization**
* **Balanced Revenue Across Fleet Tiers:** Successful booking value is well-distributed across categories, led by **Prime Sedan (₹1.06M)**, **E-Bike (₹994.76K)**, **Auto (₹992.78K)**, **Bike (₹985.07K)**, **Mini (₹973.65K)**, **Prime SUV (₹962.25K)**, and **Prime Plus (₹934.88K)**.
* **Short-Haul vs. Long-Haul Usage:** Two-wheelers and sedans averaged **24.28 – 25.70 km** per trip (accumulating **41K – 48K km** each), whereas **Auto** served short-distance urban trips averaging **10.00 km** (**18K km** total).

![Vehicle Type Breakdown](visuals/02_vehicle_type.png)

**Category 3: Revenue & Payment Method Performance**
* **Digital & Cash Concentration:** **Cash** and **UPI** overwhelmingly dominate rider payments, whereas **Credit Card** and **Debit Card** contribute a minimal fraction of total booking value.
* **Top 5 High-Value Customers:** The top 5 riders (`CID836942`, `CID749265`, `CID353074`, `CID307511`, and `CID185837`) contributed **₹17,010** in combined booking value, led by `CID836942` at **₹3,757**.
* **Consistent Daily Distance Output:** Daily total ride distance remained steady at roughly **9K – 10.5K km per day** across the 30-day window.

![Revenue Analysis](visuals/03_revenue.png)

**Category 4: Cancellation Root-Cause Analysis**
* **Driver Cancellation Drivers (`3.65K` rides):** *"Personal & Car related issue"* was the #1 driver cancellation reason at **1.26K rides (34.56%)**, followed by *"Customer related issue"* (**1.06K / 29.12%**), *"Customer was coughing/sick"* (**0.74K / 20.31%**), and *"More than permitted people in the vehicle"* (**0.59K / 16.01%**).
* **Customer Cancellation Drivers (`2.08K` rides):** *"Driver is not moving towards pickup location"* led customer cancellations at **610 rides (29.31%)**, followed closely by *"Driver asked to cancel"* (**552 / 26.53%**), *"Change of plans"* (**408 / 19.61%**), *"AC is not working"* (**320 / 15.38%**), and *"Wrong Address"* (**191 / 9.18%**).

![Cancellation Analysis](visuals/04_cancellation.png)

**Category 5: Driver & Customer Rating Benchmarks**
* **Driver Ratings:** **Prime Plus** achieved the highest average driver rating (**4.01**), followed by **Prime Sedan**, **Prime SUV**, and **E-Bike** at **4.00**, and **Mini**, **Auto**, and **Bike** at **3.99**.
* **Customer Ratings:** **Mini** recorded the highest average customer rating (**4.02**), followed by **Prime Plus** and **Auto** (**4.00**), **Prime Sedan** (**3.99**), and **Prime SUV**, **Bike**, and **E-Bike** (**3.98**).

![Ratings Overview](visuals/05_ratings.png)

### Recommendations

Based on these insights, the following recommendations are put forth:

* **Preventative Vehicle Maintenance & Driver Incentives:** Introduce pre-shift vehicle health checklists and low-cancellation bonus tiers to reduce the **1.26K (34.56%)** driver cancellations caused by *"Personal & Car related issue"*.
* **Automated Dispatch & Anti-Solicitation Penalties:** Trigger automatic driver re-assignment when GPS movement stalls (addressing the **29.31%** customer cancellations for unmoving drivers) and penalize drivers who ask riders to cancel (**26.53%**).
* **Fleet AC Audits During Peak Summer:** Enforce mandatory AC functionality checks for sedan and hatchback tiers to eliminate the **15.38%** customer cancellations caused by non-working air conditioning.
* **Peak-Hour Fleet Rebalancing:** Increase driver availability incentives during high-demand days (such as July 24–25) to capture the **2,020 (9.9%)** unfulfilled `Driver Not Found` requests.
* **UPI & Top-Rider Loyalty Programs:** Launch targeted UPI cashback offers and VIP retention rewards for high-frequency customers like `CID836942` and `CID749265`.

### Assumptions

* Data completeness and accuracy from the cleaned OLA bookings dataset (`data/processed/`) are assumed post-preprocessing.
* All Key Performance Indicators (KPIs) and DAX measures reflect the **July 1, 2024 – July 30, 2024** reporting window without external imputation.
* Realized revenue (`Total Bookings Value` / `Success Booking Value`) includes only completed trips (`Booking_Status = 'Success'`), excluding canceled or unfulfilled bookings.
* External operational variables such as weather conditions, live traffic congestion, and dynamic surge pricing multipliers were not present in the source dataset.
