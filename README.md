🎮 Video Game Sales Analysis

📌 Project Overview

This project explores a historical dataset of video game sales to identify patterns that contribute to a game’s commercial success. The analysis focuses on platform performance, genre popularity, regional preferences, review scores, and hypothesis testing to generate business insights that could support marketing and product decisions for the 2017 market.

⸻

📂 Dataset

The dataset contains historical information on video games, including:

* Game name
* Platform
* Release year
* Genre
* Global and regional sales
* Critic scores
* User scores
* ESRB ratings

⸻

🎯 Business Objective

The objective of this project is to identify patterns that can help predict the success of video games in 2017 by answering questions such as:

* Which platforms are growing or declining?
* Which genres generate the highest sales?
* How do review scores relate to sales?
* How do customer preferences differ across regions?
* Are there significant differences in user ratings between platforms and genres?   

⸻

🧹 Data Preparation

The dataset was prepared before the analysis by:

* Handling missing values
* Converting data types
* Creating the total_sales feature
* Removing inconsistent records
* Filtering the analysis to the 2014–2016 period when appropriate

⸻

📊 Exploratory Data Analysis

The following analyses were performed:

Platform Sales Trends (2014–2016)

To identify the leading platforms during the most recent period, total sales were analyzed from 2014 to 2016. This visualization highlights how sales evolved over time and helps identify platforms experiencing growth or decline.

<p align="center">
  <img src="images/platform_sales_trends.png" width="850">
</p>

⸻

Top Five Platforms

The analysis below compares the cumulative global sales of the five best-performing gaming platforms during the selected period.

<p align="center">
  <img src="images/top5_platforms.png" width="750">
</p>

⸻

Distribution of Global Sales Across Platforms

A boxplot was used to compare the distribution of global sales across the leading platforms. This analysis highlights variability, median sales, and potential outliers.

<p align="center">
  <img src="images/platform_boxplot.png" width="800">
</p>

⸻

Relationship Between Reviews and Sales (PS4)

To investigate whether review scores influence commercial success, critic and user ratings were compared with global sales using PS4 games as the reference platform.

<p align="center">
  <img src="images/ps4_reviews_sales.png" width="800">
</p>

⸻

Global Sales by Genre

This visualization compares the performance of each game genre, allowing the identification of the most commercially successful categories.

<p align="center">
  <img src="images/global_sales_by_genre.png" width="800">
</p>

⸻

📈 Statistical Hypothesis Testing

Xbox One vs PC

* H₀: The average user ratings for Xbox One and PC are equal.
* H₁: The average user ratings are different.

Result: Fail to reject H₀ (p-value = 0.1160).

⸻

Action vs Sports

* H₀: The average user ratings for Action and Sports games are equal.
* H₁: The average user ratings are different.

Result: Reject H₀ (p-value < 0.05).

⸻

💡 Business Insights

Summarize as bullets:

* Current-generation platforms (PS4 and Xbox One) dominated sales in North America and Europe.
* Nintendo 3DS remained the leading platform in Japan.
* Action and Shooter were the highest-selling genres worldwide.
* Critic scores showed a stronger relationship with sales than user scores.
* Consumer preferences varied considerably across regions.
* Genre had a statistically significant impact on user ratings.

⸻

🔍 Key Findings

* PS4 consistently generated the highest sales during the analyzed period.
* Action games were the market leaders in global revenue.
* Critic reviews moderately influenced game sales.
* User reviews alone were poor predictors of commercial success.
* Regional markets exhibited distinct platform and genre preferences.

⸻

🛠️ Tools & Technologies

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* SciPy
* Jupyter Notebook