# Climate Change: Water Technology Adaptation in Africa

The dataset utilized comprises variables that assess how technology has responded to water variability caused by climate change in Africa. The primary focus will be on the number of patents related to water technologies, aiming to observe how individuals have registered new technology and identify those specifically involving water adaptation for addressing climate change.

First, I loaded the 'Adaptation_Innovation_in_Water_Sector_in_Africa.csv' into MySQL environment and executed the following code below.

## SQL Exploratory Data Analysis (EDA)

```sql
# Query the full table

RENAME TABLE adaptation_innovation_in_water_sector_in_africa TO climate;
SELECT * FROM climate;

# Oberserving some nulls; removing from table
DESCRIBE climate;

CREATE TABLE water_climate AS
SELECT *
FROM climate 
WHERE 
    Country <> '' AND
    `Country_[0]` <> '' AND
    Year <> '' AND
    `Water related Adaptation technologies` <> '' AND
    `Trade (% of GDP)` <> '' AND
    `Time required to register property (days)` <> '' AND
    `GDP per capita, PPP (constant 2011 international $)` <> '' AND
    `Employers, total (% of total employment) (modeled ILO estimate)` <> '' AND
    `Gross enrolment ratio, primary, both sexes (%)` <> '' AND
    `Water Stress Index` <> '';



#Summary Statistics

SELECT COUNT(*) FROM water_climate; #from 288 to 29 observations so I will just use climate with NULL

```
![image](https://github.com/rchlrolle/eda_climate/assets/155335768/fff2456c-0ea2-47b1-8182-cb69df6bbdc3)

### Handling NULLS

I noticed there were Nulls and attempted to remove them. This dropped my data set from 288 to 29. I decided to refrain from excluding them since there would be a significant portion of my data missing.

## Viewing Countries in Alphabetical Order
note: The `ORDER BY` function default to ascending order, so there is no need to specify here.

```sql
#Using Distinct w/ Country column
SELECT DISTINCT Country
FROM climate
ORDER BY Country;

```
![Country](https://github.com/rchlrolle/eda_climate/assets/155335768/65db590b-6ba6-44e4-89de-acc4b806ff8f)

## Additional SQL EDA script to explore dataset

```sql
# Selecting country and ordering by water stress index in descending order
SELECT Country, `Water Stress Index`
FROM climate
ORDER BY `Water Stress Index` DESC;



#Country, Year, Water index stress
SELECT Country, Year, `Water Stress Index`, `GDP per capita, PPP (constant 2011 international $)`
FROM climate
WHERE (Country, `GDP per capita, PPP (constant 2011 international $)`) IN (
    SELECT Country, MIN(`GDP per capita, PPP (constant 2011 international $)`)
    FROM climate
    GROUP BY Country
)
ORDER BY `GDP per capita, PPP (constant 2011 international $)`
LIMIT 10;

#Filtering stress index 0.5 and 0.6

SELECT Country, Year, `Water Stress Index`
FROM climate
WHERE `Water Stress Index` Between 0.5 AND 0.6;

#Filtering country

SELECT Country, Year, `Water Stress Index`
FROM climate
WHERE `Water Stress Index` > 0.5 AND (Country LIKE 'E%' OR Country LIKE 'S%');

# Finding Avg of patent
SELECT Country, AVG(`Water related Adaptation technologies`) AS avg_water_tech
FROM climate
GROUP BY COUNTRY 
ORDER BY avg_water_tech DESC
LIMIT 10;


SELECT Country
FROM climate
GROUP BY country
HAVING AVG(`Water related Adaptation technologies`) > 1; #will only work if used groupby

```

# Utilized Python and Tableau for Data Visualization

I aimed to compare the two environments, so I generated both a bar graph and a line graph. To my surprise, they exhibited significant differences. I suspect these disparities may be attributed to the presence of null values. It's possible that each environment has a unique approach to handling null values.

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

![Python Plot](https://github.com/rchlrolle/eda_climate/assets/155335768/b8a3748f-fe1a-42f0-bf9a-64e695ba6d01)

![Tableau Visual](https://github.com/rchlrolle/eda_climate/assets/155335768/2086fecf-6295-4a28-ab49-7f76199d0527)
