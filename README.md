#  Google Playstore App Analysis  

## Project Overview  
This project explores Google Play Store data to uncover trends in app installs, category performance, pricing models, and factors influencing popularity.  
The analysis was conducted in **SQLite (SQL)** for data cleaning and transformation, and results were visualized in **Power BI**.  

---

## Business Questions  
1. Which categories have the highest total installs?  
2. Which categories have the highest average installs per app?  
3. What’s the distribution of installs between free vs. paid apps?  
4. Which specific apps dominate installs within their category?  
5. Has app size (MB) or rating shown any correlation with installs?  

---

## Tools & Skills  
- SQL & SQLite: data cleaning, transformation, window functions, aggregation  
- Power BI: data visualization, dashboards, storytelling  
- Data wrangling: converting messy fields (`1,000,000+` → integers, KB/MB → MB standardization)  

---

## Insights  

### Q1. Total Installs by Category  
- Games and Communication apps dominate overall installs, followed by Productivity, Social, and Tools.  
- These represent the largest **market opportunities**.  

### Q2. Average Installs per App  
- On a per-app basis, Communication, Social, and Video apps outperform Games.  
- This suggests **consistent popularity** across these categories, not just a few breakout hits.  

### Q3. Free vs. Paid Distribution  
- Free apps account for **99.9% of total installs**, confirming that **freemium is the dominant business model** on mobile.  

### Q4. Top Apps in Each Category  
- A handful of apps dominate within their categories (e.g., Subway Surfers, Google Drive, WhatsApp, Uber, Waze, Wattpad).  
- Indicates that success is often **concentrated in a few leaders** per category.  

### Q5. Correlation of Size & Rating with Installs  
- Scatter plot (X = app size MB, Y = installs, **bubble size = rating**).  
- App size shows **no strong correlation** with installs — both small and large apps can succeed.  
- Higher-rated apps trend toward more installs, suggesting **quality drives engagement more than size**.  
- Further research (e.g., regression analysis) could quantify this relationship.  

---

## Conclusion  
This analysis highlights how SQL can be used to clean and structure raw app store data, while Power BI translates findings into clear, actionable visuals.  
It demonstrates **data wrangling, SQL querying, visualization, and business storytelling skills** — all key for data analyst roles.  

---

## Citations  
L. Gupta, "Google Play Store Apps," Feb 2019. [Online]. Available: [Kaggle Dataset](https://www.kaggle.com/lava18/google-play-store-apps)  
