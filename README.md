# Google Play Store Apps Analysis (Power BI)

In this project I analysed around 10K apps from the Google Play Store along with about 30K user reviews. I built an interactive dashboard with 6 pages in Power BI to understand what makes an app popular and well rated, and how users feel about the apps they use.

## Project Requirements

The main questions I wanted to answer were:

1. Which categories and genres have the most installs and the best ratings?
2. How do free and paid apps compare?
3. Does content rating, price or app size affect ratings and installs?
4. How often are apps updated and does it matter?
5. What do users actually say in their reviews (positive, negative, neutral) and which themes come up?

## Dataset

I used the Google Play Store Apps dataset from Kaggle, which has two files:

* **googleplaystore.csv**: app name, category, rating, reviews, size, installs, type, price, content rating, genres, last updated, versions
* **googleplaystore_user_reviews.csv**: translated review text, sentiment, polarity and subjectivity

## Tools and Technologies

* **Power BI Desktop** for building the report
* **Power Query** for cleaning and transforming the data
* **DAX** for measures like averages, medians, percentages and correlation
* **Data modelling** with a bridge table to connect apps with their reviews, plus a separate table for update gaps
* Features used: slicers, sync slicers, conditional formatting, KPI cards, gauge and combo charts

## Process

1. **Data cleaning:** removed duplicate apps, fixed wrong rows, converted Installs and Price to numbers (removed the + , and $ signs), converted Size into MB and kept "Varies with device" as its own group, and changed Last Updated into a proper date.
2. **Transformation:** created columns like Rating Band (0 to 1, 1 to 2 and so on), Install Range, Size Range and Year of last update. I also grouped review text into themes such as Ads, Bugs / Crashes, Price / Payments and Updates.
3. **Data modelling:** linked the apps table and the reviews table through a Bridge App table so filters work on both.
4. **DAX measures:** Average and Median Rating, Total Installs, Free Apps %, Top 5 Categories share, correlation between installs and rating, sentiment percentages, average days between updates and more.
5. **Dashboard design:** made 6 pages with the same header style, cards on top, charts in a clean grid with borders and no empty gaps, and slicers for Category and Type.
6. **Handling blanks:** some apps have no rating, no size (it says "Varies with device") or no reviews in the dataset. I hid the blank rating band from the slicer and made small display measures so the cards show "No reviews" or "Varies" instead of (Blank).

## Dashboard Pages

**1. Overview**
This is the main page with all the important numbers like total apps, total installs and average rating. It also shows the top 5 most installed apps, free vs paid apps and which categories get the most installs.

![Overview](images/1_overview.jpg)

**2. Category & Genre**
Here I compared categories and genres to see which ones are rated the best, which ones have the biggest apps and which genres have the most apps with over 1M installs.

![Category and Genre](images/2_category_genre.jpg)

**3. Content Rating**
On this page I wanted to check if the content rating (Everyone, Teen, Mature 17+ etc.) has any effect on how apps are rated.

![Content Rating](images/3_content_rating.jpg)

**4. Price & Size**
This page looks at whether the size or price of an app makes a difference. I also checked if apps with more installs actually get better ratings.

![Price and Size](images/4_price_size.jpg)

**5. Update Trends**
I made this page to see how recently apps were updated and how often developers push updates.

![Update Trends](images/5_update_trends.jpg)

**6. Reviews & Sentiment**
This was my favourite page to build. It shows how many reviews are positive, negative or neutral, and what people mostly talk about in high rated vs low rated apps. You can filter it by sentiment and by app rating band. I hid the blank rating band from the slicer since those apps have no rating.

![Reviews and Sentiment](images/6_reviews_sentiment.jpg)

## Key Insights

1. There are about **10K apps** with **146.63bn total installs** and an **average rating of 4.19**, so most apps are rated quite well.
2. **92.61% of apps are free.** Free apps also get far more engagement, with an average of 437K reviews compared to only 11.9K for paid apps.
3. **Game (32bn), Communication (24bn), Social, Productivity and Tools** are the top 5 categories and together hold **62.83%** of all installs.
4. Facebook, WhatsApp, Instagram, Messenger and Subway Surfers are the most installed apps (1bn+ each).
5. **Events (4.44), Education (4.38) and Art & Design (4.36)** have the highest average ratings even though they are not the biggest categories.
6. **78% of rated apps have a rating of 4.0 or above.**
7. Most apps (8.4K) are rated **Everyone**. Ratings are almost the same across content ratings (4.1 to 4.3), so content rating does not change ratings much.
8. The correlation between installs and rating is only **0.051**, which means more installs does not mean a better rating. Apps with 10M to 100M installs have the best average rating (4.38).
9. Most apps are small (4K apps under 10MB, median size 13MB), but bigger apps (50 to 100MB) get more installs on average, mainly because they are games.
10. **About 67% of apps were updated in 2018**, with a big spike in July 2018. Apps that keep updating seem to stay relevant.
11. Reviews are **64% positive, 21% negative and 15% neutral**. High rated apps (4.5+) have 70.6% positive reviews while low rated apps (below 4.0) have only 53%.
12. In low rated apps, **Bugs / Crashes** come up in 16.7% of reviews, which is double what we see for high rated apps (8.3%).

## Recommendations

1. **Focus on fixing bugs and crashes first.** It is the biggest difference between low rated and high rated apps.
2. **Use a free or freemium model.** Almost all popular apps are free, so in app purchases or ads work better than a paid download.
3. **Keep updating the app regularly.** Most of the active and well rated apps were updated recently.
4. **Look at less crowded categories** like Events, Education and Art & Design, where ratings are high and competition is lower.
5. **Do not overload the app with ads.** Ads show up as a complaint theme, so placement should be balanced.
6. **Improvements for this dashboard:** use newer Play Store data since this dataset stops in 2018, add a review time column so sentiment can be tracked over time and add more reviews because many apps have no review data.

## How to Use

1. Download or clone this repository.
2. Open `PowerBiGooglePlayStore.pbix` in Power BI Desktop.
3. Use the Category and Type slicers to filter the pages.

## Author

**Manisha Mali**

LinkedIn: [www.linkedin.com/in/manisha-mali-970b44129](https://www.linkedin.com/in/manisha-mali-970b44129)

If you liked this project or have any feedback, feel free to connect with me on LinkedIn.
