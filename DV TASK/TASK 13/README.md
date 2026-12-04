**WEEK 13 – HOTEL BOOKING DEMAND UNDERSTANDING, CLEANING & RESERVATION ANALYTICS**

**1. Introduction**

The Hotel Booking Demand Dataset contains historical reservation information from City Hotels and Resort Hotels. 
It includes booking details, customer information, cancellations, lead time, stay duration and Average Daily Rate (ADR).

The main aim of this project is to clean and analyze hotel booking data to understand reservation behavior and cancellation patterns.

**2. Objectives**

- Understand hotel reservation data and booking patterns.
- Identify and handle missing values.
- Remove duplicate records.
- Create new features using feature engineering.
- Calculate cancellation percentages.
- Compare City Hotel and Resort Hotel.
- Detect outliers using the IQR method.

**3. Dataset Description**

**Dataset:** Hotel Booking Demand Dataset  
**File:** hotel_bookings.csv  
**Libraries:** Pandas, NumPy, Matplotlib and Seaborn.

The dataset contains information about:
- Hotel type
- Customer details
- Reservation status
- Lead time
- Number of guests
- Stay duration
- Average Daily Rate (ADR)
- Market segments

**4. Tasks Performed**

**Task 1: Dataset Exploration**

- Loaded the dataset using Pandas.
- Displayed the first and last five records.
- Identified rows, columns and data types.
- Generated descriptive statistics.
- Analyzed reservation status and lead time.

**Task 2: Data Cleaning**

- Identified missing values.
- Handled missing values in country, agent, company and children columns.
- Replaced missing categorical values with "Unknown".
- Checked and removed duplicate records.
- Identified invalid and inconsistent values.

**Task 3: Feature Engineering**

Created two new columns:

1. **total_stay_duration** = stays_in_weekend_nights + stays_in_week_nights
2. **total_guests** = adults + children + babies

**Task 4: Reservation Analytics**
- Calculated total reservations.
- Identified canceled and non-canceled reservations.
- Calculated overall cancellation percentage.
- Compared cancellation percentages between City Hotel and Resort Hotel.
- Analyzed the relationship between lead time and cancellations.

**Task 5: Outlier Detection**
Used the Interquartile Range (IQR) method to detect outliers in:
- Lead Time
- Average Daily Rate (ADR)

Calculated lower and upper bounds and identified the number of outliers. Genuine outliers were retained because they may represent actual booking behavior and seasonal pricing variations.

**5. Key Findings**
- Original dataset contains 119,390 records and 32 columns.
- After removing duplicate records, 87,396 records remain.
- Canceled reservations: 24,025.
- Non-canceled reservations: 63,371.
- Overall cancellation percentage: 27.49%.
- City Hotel cancellation percentage: 30.04%.
- Resort Hotel cancellation percentage: 23.48%.
- Canceled reservations have a higher average lead time than non-canceled reservations.

**6. Conclusion**
The Hotel Booking Demand Analysis helps understand hotel reservation patterns, customer behavior and cancellation trends.

The analysis shows that City Hotels have a higher cancellation percentage than Resort Hotels. Longer lead times are also associated with increased cancellations.

Data cleaning, feature engineering and outlier detection help improve the quality of hotel booking data. These insights can support better reservation planning, cancellation management and revenue optimization
