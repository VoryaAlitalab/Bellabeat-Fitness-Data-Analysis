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

Before making any changes to the dataset, I created a log file to document all modifications and transformations performed throughout the data-processing stage.

#### Data cleaning :

 **1-Familiarising with data**

 The first step was to become familiar with the dataset by examining its structure, columns, and records.

Screenshot of the original dataset:

<img width="1334" height="600" alt="Dataset_screen" src="https://github.com/user-attachments/assets/c13f86f3-63f9-4fec-a174-46dbbdca65b2" />

**2-Checking for null and missing values**

For checking null or missing values I used **COUNTBLANK()** formula:

As shown in the highlighted cells, no blank values were identified in the selected dataset.


<img width="1427" height="660" alt="Nullvalues_screen" src="https://github.com/user-attachments/assets/6ecd0854-af61-4185-8b5d-d1ea73c36deb" />

**3-Checking the number of unique users**

The dataset documentation indicates that information was collected from 30 eligible Fitbit users. To verify the number of unique IDs in the dataset, I used the following formula:

=SUMPRODUCT(1/COUNTIF(A2:A941,A2:A941))

The formula was applied to the user ID column.

<img width="1422" height="690" alt="IDs" src="https://github.com/user-attachments/assets/903f9f7d-a14f-4ec2-9e1b-0413671ec476" />

The result showed 33 unique IDs rather than the expected 30. This discrepancy suggests that the dataset contains more unique identifiers than the reported number of participants. However, the available information does not establish why this difference exists.

**4-Data manipulation**

The next step involved performing data manipulation and transformation to prepare the dataset for analysis.

First, I checked whether the Activity_Date values were stored in the correct date format (mm/dd/yyyy). To validate the dates, I created a new column named Check Activity Date and applied the following formula:

=DATEVALUE(TEXT(B2,"mm/dd/yyyy"))


<img width="1430" height="600" alt="Dateformat" src="https://github.com/user-attachments/assets/169c7f0e-bf0c-40c7-b19e-63b3b8d3cd35" />

If a date value in cell B2 could not be interpreted in the specified format, the formula returned a #VALUE! error. I then sorted the validation column from largest to smallest to identify potential date-format inconsistencies.

Next, I created a new column named Total Activity Distance by summing the following four columns:

VeryActiveDistance

ModeratelyActiveDistance

LightActiveDistance

SedentaryActiveDistance

I also created a new column named Total Activity Minutes by summing:

VeryActiveMinutes

FairlyActiveMinutes

LightlyActiveMinutes

SedentaryMinutes

Additionally, I created a column named Activity in Hours by dividing the total activity minutes by 60.

Finally, I created a new column named Day of the Week using the values from the Activity_Date column. In Excel, I selected Format Cells, chose Custom, and entered dddd in the Type field to display the full names of the days of the week.



<img width="1060" height="706" alt="Day of the week" src="https://github.com/user-attachments/assets/7ac92ef3-fb03-46d4-a1ad-9e3a15dfb6c1" />


The data-cleaning and transformation steps were then completed, and the dataset was prepared for further analysis.



## 4-Analyse

In this section, descriptive statistical methods, including averages, maximum and minimum values, and Pivot Tables, were used to examine user activity patterns and identify trends in the Fitbit dataset.

<img width="1173" height="264" alt="Pivot1" src="https://github.com/user-attachments/assets/041d0c3d-6902-4a27-8334-4ef62e77cfd3" />



**1. Analysis of Activity Minutes:**

The total recorded activity time was 1,145,628 minutes (approximately 19,094 hours).

Sedentary activity accounted for the largest proportion, with 931,738 minutes (approximately 81% of the total recorded minutes). Lightly active activity accounted for approximately 16%, while fairly active and very active activities represented approximately 1% and 2%, respectively.

These findings indicate that most of the recorded activity time was associated with sedentary behavior, with relatively limited time spent in higher-intensity activities.


<img width="1228" height="204" alt="Pivot2" src="https://github.com/user-attachments/assets/a280d213-1e8f-4e2c-9e80-60d63dbf29a9" />

**2. Analysis of Activity Distance:**

The total recorded activity distance was approximately 5,088 km.

Light activity accounted for the largest proportion, with 3,140 km (approximately 62% of the total distance). Very active activity represented approximately 28%, while moderately active activity accounted for approximately 10%.

Interestingly, although very active minutes represented only 2% of the total recorded activity time, very active activity accounted for 28% of the total recorded distance. This suggests that higher-intensity activity contributed disproportionately to the overall distance covered.

**3. Analysis of Calories Burned:**

The average daily calorie expenditure was approximately 2,303 calories per user record.

However, this figure should be interpreted cautiously because calorie expenditure varies according to several factors, including age, body composition, physical activity levels, and individual metabolic characteristics. The available dataset does not provide sufficient information to determine the specific factors influencing calorie expenditure for each participant.



**4. Analysis of Average Daily Distance:**

On average, users recorded approximately 5.4 km of activity distance per day. This finding provides an overview of the distance recorded by participants and can be used to examine their daily activity patterns.


**5. Comparison of Daily Activity Patterns:**

The analysis also indicates that Saturdays had the highest average recorded activity levels, including distance and calories burned.

Comparing activity patterns across different days of the week helps identify variations in users' behaviour and provides insights into their fitness tracking habits.
   
## 5-Share

<img width="775" height="534" alt="Plot_Distance" src="https://github.com/user-attachments/assets/41f0ba2e-62da-4829-9d80-520d1c286683" />    






<img width="935" height="548" alt="Plot_Calories" src="https://github.com/user-attachments/assets/bd0803de-d63b-401d-bcd3-0d65aee213a2" />


**Analysis of Activity Patterns and Calories Burned:**

The charts above show that Tuesdays and Saturdays recorded relatively high levels of walking activity and calorie expenditure. These observations suggest a possible positive relationship between physical activity distance and calories burned.

However, further statistical analysis would be required to determine the strength of this relationship.

<img width="765" height="467" alt="Plot_Mixed" src="https://github.com/user-attachments/assets/5e9809c7-3228-428e-bc6e-b0c211afa073" />

**Calories Burned and Daily Steps:**

The scatter plot illustrates the relationship between the number of steps taken and calories burned.

The following observations can be drawn from the chart:

1.There appears to be a positive correlation between the number of steps taken and calories burned, suggesting that users who take more steps generally tend to burn more calories.

2.The plotted data suggest that calorie expenditure increases across much of the observed range of daily steps. However, the pattern appears to become less pronounced beyond approximately 15,000 steps. This observation would require further investigation before drawing a firm conclusion.

<img width="861" height="457" alt="Plot_Activity(pie)" src="https://github.com/user-attachments/assets/3cc4014d-0b36-4e0c-8c5c-e42a8e217111" />


**Percentage Distribution of Activity Minutes:**

The pie chart illustrates the distribution of recorded activity minutes across four activity categories.

The main findings are:

1.Sedentary activity accounts for the largest proportion of recorded activity time, representing approximately 81% of the total. This indicates that most recorded time was spent in sedentary behaviour.

2.Lightly active activity accounts for approximately 16% of the recorded minutes, while fairly active and very active activities represent approximately 1% and 2%, respectively.

3.The relatively small proportions of fairly active and very active minutes suggest limited engagement in higher-intensity physical activities among the recorded observations.

These findings highlight an opportunity for Bellabeat to encourage greater engagement with physical activity through personalised feedback, activity reminders and features that motivate users to incorporate more movement into their daily routines.


## 6-Act

**Key Findings**

The analysis indicates that the majority of recorded activity time (81.3%) is associated with sedentary behaviour. This suggests that users primarily use their Fitbit devices to monitor daily activity patterns, with relatively limited engagement in higher-intensity physical activities.

The analysis also reveals variations in recorded activity levels throughout the week. Saturdays have the highest average activity levels, while Sundays have the lowest. This pattern may suggest that users engage in different activity routines depending on the day of the week. However, further investigation would be needed to understand the reasons behind these differences.

**Recommendations for Bellabeat's Marketing Strategy:**

Based on the findings, the following recommendations could help Bellabeat improve user engagement and encourage healthier activity habits:

**1. Introduce Personalised Sunday Notifications**

Since Sunday records the lowest average activity levels, the Bellabeat app could introduce personalised notifications encouraging users to incorporate light physical activities into their daily routines. Rewards, achievement badges, or in-app incentives could also be introduced to motivate participation.

**2. Develop Weekly Physical Activity Campaigns**

Bellabeat could introduce weekly wellness campaigns encouraging users to take short activity breaks throughout the day, particularly during periods of prolonged sedentary behaviour. These campaigns could include walking challenges, daily movement goals, and personalised activity reminders.

**3. Encourage Consistent Daily Movement**

Given the high proportion of recorded sedentary minutes, Bellabeat could introduce features that remind users to take regular movement breaks and gradually increase their daily activity levels. Personalised progress reports could help users monitor their achievements and maintain motivation.

**4. Strengthen User Engagement Through Gamification**

Introducing achievement badges, progress tracking, weekly challenges, and rewards could encourage users to interact more frequently with the app and develop consistent physical activity habits.

## *Conclusion:*

The analysis highlights an opportunity for Bellabeat to strengthen its position in the smart wellness market by using data-driven insights to improve user engagement. By introducing personalised notifications, interactive wellness campaigns, and motivational features, Bellabeat could encourage users to become more physically active and develop healthier daily routines.

These recommendations demonstrate how fitness tracker data can be translated into practical marketing strategies and opportunities for product development.







