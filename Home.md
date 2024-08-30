# Climate Change: Water Technology Adaptation in Africa

The dataset utilized comprises variables that assess how technology has responded to water variability caused by climate change in Africa. The primary focus will be on the number of patents related to water technologies, aiming to observe how individuals have registered new technology and identify those specifically involving water adaptation for addressing climate change.

First, created a new schema 'water_adapt' and then I uploaded the 'Adaptation_Innovation_in_Water_Sector_in_Africa.csv' into MySQL environment executing the following code below.

## SQL Exploratory Data Analysis (EDA)

```sql
# Query the full table
SELECT * FROM climate;

```
![image](https://github.com/user-attachments/assets/856805f2-53b4-4a21-8760-65deab735952)


```sql
# Removing nulls from table
DESCRIBE Adaptation;

CREATE TABLE water_adapt AS
SELECT Country AS Country,
       Year AS Year,
       Water_related_Adaptation_technologies AS WaterTech,
       Trade_percent_of_GDP AS TradeGDP,
       Time_required_to_register_property_days AS RegTime,
       GDP_per_capita AS GDP,
       Employers__tot_percent_total_employment AS Employers,
       Water_Stress_Index AS WaterStress
FROM Adaptation
WHERE (Country IS NOT NULL AND Country <> '')
  AND (Year IS NOT NULL AND Year <> '')
  AND (Water_related_Adaptation_technologies IS NOT NULL AND Water_related_Adaptation_technologies <> '')
  AND (Trade_percent_of_GDP IS NOT NULL AND Trade_percent_of_GDP <> '')
  AND (Time_required_to_register_property_days IS NOT NULL AND Time_required_to_register_property_days <> '')
  AND (GDP_per_capita IS NOT NULL AND GDP_per_capita <> '')
  AND (Employers__tot_percent_total_employment IS NOT NULL AND Employers__tot_percent_total_employment <> '')
  AND (Water_Stress_Index IS NOT NULL AND Water_Stress_Index <> '');

```
![image](https://github.com/user-attachments/assets/ce21cbac-91b3-4394-816b-7a1be903eeb5)

```sql
#Summary Statistics

SELECT COUNT(*) FROM water_adapt; #from 288 to 29 observations

```
![image](https://github.com/user-attachments/assets/fc9386d2-89c0-4c41-bb35-4eedb51f82ee)



## Viewing Countries in Alphabetical Order
note: The `ORDER BY` function default to ascending order, so there is no need to specify here. We can observe that there are 10 countries in this dataset.

```sql
#Using Distinct w/ Country column
SELECT DISTINCT Country
FROM water_adapt
ORDER BY Country;

```
![image](https://github.com/user-attachments/assets/4cc1aa68-c9b0-4100-9eaf-fba3c13a49ab)


Kenya is shown to have the highest water stress on average.

```sql
# Selecting country and ordering by water stress index in descending order
SELECT Country, AVG(WaterStress) AS AvgWaterStress
FROM water_adapt
GROUP BY Country
ORDER BY AvgWaterStress DESC;

```
![image](https://github.com/user-attachments/assets/48cb501e-c6e5-496d-afc6-22225c220f7c)

## Additional SQL Queries to explore dataset

```sql
#Country, Year, Water index stress
SELECT Country, Year, WaterStress, GDP
FROM water_adapt
WHERE (Country, GDP) IN (
    SELECT Country, MIN(GDP)
    FROM water_adapt
    GROUP BY Country
)
ORDER BY GDP;

#Filtering stress index 0.5 and 0.6
SELECT Country, Year, WaterStress
FROM water_adapt
WHERE WaterStress Between 0.5 AND 0.6;

#Water Stress less than 0.5
SELECT Country, AVG(WaterStress)
FROM water_adapt
WHERE WaterStress < 0.5
GROUP BY Country;


# Finding Avg of patent
SELECT Country, WaterStress, AVG(WaterTech) AS avg_water_tech
FROM water_adapt
GROUP BY COUNTRY, WaterStress
ORDER BY avg_water_tech DESC;


SELECT Country
FROM water_adapt
GROUP BY Country
HAVING AVG(WaterTech) > 1; #will only work if used groupby
```

# Utilized Python and Tableau for Data Visualization

### After viewing the data, I would like to answer: 
* Does the water stress index correlate with the country's GDP?
* Does implementing water technologies improve country's water index?

I will now use Python and Tableau to answer these questions.

## Python script

```python
import pandas as pd
import matplotlib.pyplot as plt
from matplotlib.ticker import FuncFormatter

climate = pd.read_csv('Adaptation_Innovation_in_Water_Sector_in_Africa.csv')
climate.head()

# Create a figure and axis object
fig, ax = plt.subplots()

# Plot the line graph
ax.plot(climate['Year'], climate['Water_Stress_Index'], color='blue', marker='o', linestyle='-')

# Adding title and labels for the line graph
ax.set_title('Water Stress Index and Water Adaptation Technologies over Time')
ax.set_xlabel('Year')
ax.set_ylabel('Water Stress Index')


# Set x-axis limits
ax.set_xlim(1999, 2017)  # Adjust the limits as needed

# Format x-axis tick labels to remove decimals
ax.xaxis.set_major_formatter(FuncFormatter(lambda x, _: '{:.0f}'.format(x)))


# Twin the x-axis to create a secondary y-axis for the bar graph
ax2 = ax.twinx()

# Plot the bar graph
ax2.bar(climate['Year'], climate['Water_related_Adaptation_technologies'], color='green', alpha=0.5)

# Adding labels for the bar graph
ax2.set_ylabel('Water Adaptation Technologies (#)')


# Displaying plot
plt.show()

```
# Python Plot
![Python Plot](https://github.com/rchlrolle/eda_climate/assets/155335768/b8a3748f-fe1a-42f0-bf9a-64e695ba6d01)

# Tableau Plot
![Tableau Visual](https://github.com/rchlrolle/eda_climate/assets/155335768/2086fecf-6295-4a28-ab49-7f76199d0527)
