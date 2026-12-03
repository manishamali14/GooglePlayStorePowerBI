# App Insights Unlocked: Google Play Store Analysis (Power BI)

## Project Overview
In this project I analysed Google Play Store data to find out what makes an app successful. I cleaned the data, built a data model and created an interactive Power BI dashboard that answers 25 business questions.

## Requirements
* Find the key factors behind an app's success.
* Understand user preferences and behaviour.
* Study the impact of category, size and price on ratings, reviews and installs.
* Clean the data: handle missing values, fix data types, remove duplicates, standardise text and format dates.

## Dataset
[Google Play Store Apps (Kaggle)](https://www.kaggle.com/datasets/lava18/google-play-store-apps): 10,841 apps and 64,295 user reviews.

## Tools and Technologies
Power BI Desktop, Power Query (M), DAX and data modelling.

## Process
1. **Data Cleaning:** removed exact duplicates and one corrupted row (10,357 apps left), converted Installs, Price and Size to numbers, kept missing ratings blank instead of guessing them, standardised category names and converted dates. Cleaned reviews down to 29,692.
2. **Data Modelling:** linked apps and reviews with a bridge table and added helper columns for size, install, price and rating ranges.
3. **Dashboard:** created DAX measures and built 7 report pages with slicers and a drill through page for app details.

## Key Insights
* Average app rating is 4.19 across 33 categories.
* 92.6% of apps are free and they get about **37 times more reviews** than paid apps.
* Facebook, WhatsApp, Instagram, Messenger and Subway Surfers lead with over 1 billion installs each.
* Game and Communication have the most installs, and Events has the highest rating (4.44).
* More installs do not mean a better rating (correlation 0.05).
* Bigger apps get more installs, while very expensive apps get the lowest ratings.
* Low rated apps get twice as many complaints about bugs and crashes.

## Recommendations
1. Launch apps as free and earn through in app purchases.
2. Focus on Game, Communication, Productivity and Tools.
3. Test updates well and fix bugs quickly to avoid bad reviews.
4. Limit ads and keep paid apps between $0.99 and $3.99.
5. Design for the Everyone audience to reach the most users.

## Author
**Manisha Mali**, Data Analyst
[LinkedIn](https://www.linkedin.com/in/manisha-mali-970b44129)
