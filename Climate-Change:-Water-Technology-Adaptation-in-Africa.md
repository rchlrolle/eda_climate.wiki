The dataset utilized comprises variables that assess how technology has responded to water variability caused by climate change in Africa. The primary focus will be on the number of patents related to water technologies, aiming to observe how individuals have registered new technology and identify those specifically involving water adaptation for addressing climate change.

First, created a new schema 'water_adapt' and then I uploaded the 'Adaptation_Innovation_in_Water_Sector_in_Africa.csv' into MySQL environment executing the following code below.

## SQL Exploratory Data Analysis (EDA)

```sql
# Query the full table
SELECT * FROM climate;

```
![](https://github.com/user-attachments/assets/856805f2-53b4-4a21-8760-65deab735952)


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
![](https://github.com/user-attachments/assets/ce21cbac-91b3-4394-816b-7a1be903eeb5)

```sql
#Summary Statistics

SELECT COUNT(*) FROM water_adapt; #from 288 to 29 observations

```
![](https://github.com/user-attachments/assets/fc9386d2-89c0-4c41-bb35-4eedb51f82ee)



## Viewing Countries in Alphabetical Order
note: The `ORDER BY` function default to ascending order, so there is no need to specify here. We can observe that there are 10 countries in this dataset.

```sql
#Using Distinct w/ Country column
SELECT DISTINCT Country
FROM water_adapt
ORDER BY Country;

```
![](https://github.com/user-attachments/assets/4cc1aa68-c9b0-4100-9eaf-fba3c13a49ab)


Kenya is shown to have the highest water stress on average.

```sql
# Selecting country and ordering by water stress index in descending order
SELECT Country, AVG(WaterStress) AS AvgWaterStress
FROM water_adapt
GROUP BY Country
ORDER BY AvgWaterStress DESC;

```
![](https://github.com/user-attachments/assets/48cb501e-c6e5-496d-afc6-22225c220f7c)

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

I will now use Python and Tableau for data visualization and analysis.

## Python script

```python
import pandas as pd
import matplotlib.pyplot as plt

# Load the data from the CSV file
water_adapt = pd.read_csv('water_adapt.csv')

# Group by 'Country' and calculate the average 'WaterStress'
country_grouped = water_adapt.groupby('Country')['WaterStress'].mean().reset_index()

# Create a bar graph
plt.figure(figsize=(10, 6))
plt.bar(country_grouped['Country'], country_grouped['WaterStress'], color='blue')

# Adding title and labels for the bar graph
plt.title('Average Water Stress Index by Country')
plt.xlabel('Country')
plt.ylabel('Average Water Stress Index')

# Rotate x-axis labels for better readability
plt.xticks(rotation=45, ha='right')

# Display the plot
plt.tight_layout()  # Adjust layout to prevent label cut-off
plt.show()
```
# Python Plot
![Python Plot](https://github.com/user-attachments/assets/fa8cbce2-bc6e-4924-add8-9fe193c13f15)

# Tableau Plot
With the few examples we have, it can be observed that South Africa, being the most progressive, has the most water technologies. However, Morocco best their water stress index with .2658 and 10 water technologies. South Africa has 0.3003. It would be interesting to explore why these differences exist, or are you looking to draw conclusions based on this comparison?

![](https://github.com/user-attachments/assets/e23a05ed-3670-4b3e-bdc7-30448e90b124)

## Analysis

### Does implementing Water technologies improve the country's Water Stress Index?

```python
# Load the data from the CSV file
water_adapt = pd.read_csv('water_adapt.csv')

# Perform Pearson correlation
correlation, p_value = pearsonr(water_adapt['WaterStress'], water_adapt['WaterTech'])

print(f'Pearson correlation coefficient: {correlation}')
print(f'P-value: {p_value}')

# If p_value < 0.05, the correlation is statistically significant.
if p_value < 0.05:
    print("There is a significant correlation between WaterStress and WaterTech.")
else:
    print("There is no significant correlation between WaterStress and WaterTech.")

```

#### Results

`Pearson correlation coefficient: -0.04070354047542078
P-value: 0.8339485964798368
There is no significant correlation between WaterStress and WaterTech.`

Both the Pearson correlation coefficient and the p-value suggest that there is no meaningful or significant linear relationship between the implementation of water-related technologies (WaterTech) and the Water Stress Index across the 29 observations in this dataset. The weak correlation and high p-value indicate that any relationship observed is likely due to random chance rather than a true underlying effect.

Given that the dataset originally had 300 rows but many nulls, expanding the dataset with more complete and accurate data points would be beneficial. This would help to better understand the potential relationships and provide more robust results. Improving data quality and increasing the sample size will be key to conducting a more reliable analysis in the future.
