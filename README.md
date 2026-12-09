# Bellabeat-Fitness-Data-Analysis
 

The case study follows the six-step data analysis process : Ask, Prepare, Process, Analyse, Share, and Act.

## Scenario:

Founded in 2013, Bellabeat has experienced rapid growth, establishing itself as a technology-driven wellness company focused on women's health. The company offers five main products: the Bellabeat app, Leaf, Time, Spring, and Bellabeat Membership.

Although Bellabeat is currently a successful small company, it has significant potential to expand its presence in the global smart device market. We have been tasked with analysing smart device usage data to better understand how consumers interact with and use their devices. The insights gained from this analysis will help inform the company's marketing strategy and identify opportunities for future growth.
## 1-Ask
Business Task:

Analyse Fitbit fitness tracker data to understand how consumers use fitness tracking devices and identify usage patterns and trends. The findings will provide actionable insights to support and inform Bellabeat's marketing strategy.

Stakeholders:

Primary stakeholders: Urška Sršen and Sando Mur, members of Bellabeat's executive team.

Secondary stakeholders: Bellabeat's marketing analytics team.
## 2-Prepare

**Data Source: Fitbit Fitness Tracker Data**

The dataset, available on Kaggle, contains personal fitness tracker data from 30 eligible Fitbit users who consented to share their personal tracking information. The dataset includes minute-level records of physical activity, heart rate, and sleep patterns, as well as information about daily activity levels and step counts. These data can be used to explore users' activity patterns and health-related behaviours.

**Data Source Evaluation (ROCCC)**

ROCCC is a framework used to evaluate data quality based on five criteria: Reliable, Original, Comprehensive, Current, and Cited.

 **Reliable** — _LOW_ — The dataset has a relatively small sample of 30 eligible participants, which limits its representation and the generalizability of the findings.

**Original** — _LOW_ — The data were collected through a third-party platform, Amazon Mechanical Turk, rather than directly by the company conducting this analysis.

**Comprehensive** — _MED_ —The dataset contains several variables related to physical activity, heart rate, and sleep monitoring. However, the small sample size and limited observation period may restrict the scope of the analysis.

**Current** — _LOW_ —The dataset is relatively old, as it was collected in 2016. Therefore, it may not fully reflect current fitness tracking behaviors and technology usage patterns.

**Cited** — _LOW_ — Although the dataset is available on Kaggle, the original data collection process and source documentation have limitations, making it difficult to independently verify all aspects of the data.

**Data selection:** The dailyActivity_merged.csv file was selected for this analysis. Before making any modifications, a copy of the original dataset was created to preserve the raw data and ensure that the original information remained unchanged.


## 3-process

Before making changes in the dataset we created a log file and record all changes in it through the process phase

Data cleaning :

 **1-Familiarize with data**
 
 Screenshot from data set 
<img width="1334" height="600" alt="Dataset_screen" src="https://github.com/user-attachments/assets/c13f86f3-63f9-4fec-a174-46dbbdca65b2" />

**2-Checking null and missing values**

For checking null or missing values I used **COUNTBLANK()** formula:

As you can see in highlighted cells there are no null values in the dataset 

<img width="1427" height="660" alt="Nullvalues_screen" src="https://github.com/user-attachments/assets/6ecd0854-af61-4185-8b5d-d1ea73c36deb" />

**3-Check the amount of users**

It is claimed that there are 30 unique IDs in the dataset and we will check that it is true or not by using this formula: =SUMPRODUCT(1/COUNTIF(A2:A941,A2:A941)) on the range of IDs column

<img width="1422" height="690" alt="IDs" src="https://github.com/user-attachments/assets/903f9f7d-a14f-4ec2-9e1b-0413671ec476" />

There are 33 unique IDs, instead of 30 unique IDs as expected. Some users may have created additional IDs during the survey period.

**4-Data manipulation**

Now we will  perform some data manipulation/transformation.

At first we check the Activity_Date that is entered in the right format "mm/dd/yyyy" by add new column named check activity date and using this formula : =DATEVALUE(TEXT(B2,"mm/dd/yyyy"))

<img width="1430" height="600" alt="Dateformat" src="https://github.com/user-attachments/assets/169c7f0e-bf0c-40c7-b19e-63b3b8d3cd35" />

If there is wrong date format as the value entered in cell B2  the formula returned #VALUE! error. After that we can sort the check activity date column by largest to smallest values and find the wrong format values.

I created new column named Total Activity Distance and summarize the four columns VeryActiveDistance, ModeratelyActiveDistance,LightActiveDistance,SedentaryActiveDistance.

I created a new column named Total Activity Minutes and summarize the four coloumns VeryActiveMinutes, ModeratelyActiveMinutes,LightActiveMinutes,SedentaryActiveMinutes.

Also I created new column named Activity in hour by dividing total activity in minutes by 60.

Let's create a new column named day of the week and copy the Activity Date values in it and wright click on the column and select format cell, in the new window select custom and in the type section enter "dddd" .

<img width="1060" height="706" alt="Day of the week" src="https://github.com/user-attachments/assets/7ac92ef3-fb03-46d4-a1ad-9e3a15dfb6c1" />

Data cleaning and manipulation is completed. Data is now ready to be analyzed.



## 4-Analyze

In this section we will do some analysis like average,max,min and using pivot table.

<img width="1261" height="233" alt="Pivot1" src="https://github.com/user-attachments/assets/a7f87e39-87cf-4ce5-adf8-8163ca2b73b2" />

1.The total activity logged in the app is 1145628 minutes or 190938 hour. The majority logging is sedentary users with 931738 minutes or 15529 hour and making 81% total minutes after that is light active users with 16%, fairly active users 1% and **very active users just 2%.** 

<img width="1228" height="204" alt="Pivot2" src="https://github.com/user-attachments/assets/a280d213-1e8f-4e2c-9e80-60d63dbf29a9" />

2. The total activity distance logged in the app is 5088 km . The majority logging is light activity users with 3140 km and making 62% total distance, after that is very active users with 28% and moderate activity users is 10%. **It shows that the very active users with 2% of total duration of activity made the 28% of the total distance.**

3.The average calories burned is 2,303 calories equivalent to 0.6 pound. Could not be interpreted into detail as calories burned depend on several factors such as the age, weight, daily tasks, exercise, hormones and daily calorie intake. Source: Health Line article

4.People spent more time, more steps and burnt more calories on Tuesday.

5. On average, users logged 5.4km which is not adequate. As recommended, an adult has to aim at least 6-8km per day to benefit from general health, weight loss and fitness improvement. Source: health.com
6. On average, People spent more time, more distance and burnt more calories on Saturdays.
   
## 5-Share

<img width="775" height="534" alt="Plot_Distance" src="https://github.com/user-attachments/assets/41f0ba2e-62da-4829-9d80-520d1c286683" />




<img width="935" height="548" alt="Plot_Calories" src="https://github.com/user-attachments/assets/bd0803de-d63b-401d-bcd3-0d65aee213a2" />


In two above charts we can see that the Saturdays and Tuesdays are the maximum days that users walk the path and also the maximum calories bured in that days. Therefore It may be correlation between the distance and burnt calories.

<img width="765" height="467" alt="Plot_Mixed" src="https://github.com/user-attachments/assets/5e9809c7-3228-428e-bc6e-b0c211afa073" />

Calories burned for every step taken:

The scatter plot, shows that:

1.There is a positive correlation between the distance and amount of burnt calories.

2.We observed that intensity of calories burned increases when users are at the range of > 0 to 15,000 steps with calories burn rate cooling down from 15,000 steps onward.

<img width="861" height="457" alt="Plot_Activity(pie)" src="https://github.com/user-attachments/assets/3cc4014d-0b36-4e0c-8c5c-e42a8e217111" />


Percentage of Activity in Minutes:

From the pie chart,

1.Sedentary minutes takes the biggest slice at 81%. This indicates that users are using the FitBit app to log daily activities such as daily commute and inactive movements.

2.The app appears to be underutilized for tracking fitness activities, as reflected in the very low percentages of users engaging in fairly active (1%) and very active (2%) activities. This is concerning, particularly given that Fitbit was designed to encourage and promote physical activity and healthier lifestyles.

## 6-Act

The majority of users (81.3%) use the Fitbit app to monitor sedentary behaviour rather than actively tracking their health habits. This suggests that the app is primarily being used to monitor inactivity, with limited engagement in broader health and fitness tracking.

Saturdays have the highest and Sundays have the lowest average of tracked activity maybe the users tend to stay at home and take rest on Sundays.

**Using the findings to influence Bellabeat marketing strategy:**

- On Sundays, Bellabeat app can prompt notifications to encourage users to exercise with some internal app gifts.

  
- Healthy  campaign can encourage users to have short active exercises during the week specially on Sundays  where we see the lowest distance and most sedentary minutes.






