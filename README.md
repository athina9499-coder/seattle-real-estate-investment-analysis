# Seattle Airbnb Market Analysis
### Exploratory Data Analysis & Investment Opportunities

## 1. Project Overview

This project explores the Seattle short-term rental market using Airbnb data to identify potential real estate investment opportunities.

Taking the perspective of a real estate consultancy, the objective is to provide data-driven insights into market structure, pricing patterns, customer preferences, and property characteristics that may influence investment decisions.

Through Exploratory Data Analysis (EDA), the project examines the competitive landscape and identifies neighbourhoods and property types that may deserve further investment consideration.

## 2. Business Objective

The main objective is to understand the Seattle Airbnb market and identify potential investment opportunities by examining:

- Geographical distribution and market concentration
- Property types and characteristics
- Nightly pricing patterns and seasonality
- Guest activity and listing availability
- Customer satisfaction and review patterns
- Potential investment opportunities

## 3. Main Research Question

**Which neighbourhoods and property types in Seattle present the most promising opportunities for short-term rental investments?**

To address this question, the analysis is organized into four main EDA areas and a final exploratory investment assessment.

## 4. Data Source

**Dataset:** Seattle Airbnb Open Data  
**Platform:** Kaggle  
**Source:** https://www.kaggle.com/datasets/airbnb/seattle

The dataset consists of three CSV files:

| Dataset | Description |
|---|---|
| listings.csv | Property characteristics, location, pricing, availability and ratings |
| calendar.csv | Daily availability and pricing information |
| reviews.csv | Historical guest reviews and written feedback |

The data provides a historical snapshot of Seattle's Airbnb market, covering listings, calendar records and guest reviews.

## 5. Tools & Technologies

- **Python** – Data analysis and processing
- **Pandas & NumPy** – Data manipulation and numerical analysis
- **Matplotlib & Seaborn** – Data visualization
- **Jupyter Notebook** – Exploratory analysis
- **NLTK & Scikit-learn** – Text preprocessing and review analysis
- **Git & GitHub** – Version control and project documentation

## 6. Methodology & Exploratory Data Analysis

The project follows a structured data analysis workflow:

1. Data understanding and exploration
2. Data cleaning and preprocessing
3. Exploratory Data Analysis
4. Interpretation of findings
5. Exploratory investment assessment

### 6.1 Market Structure Analysis

**Objective:** Understand the competitive structure of Seattle's Airbnb market.

Research questions:

- Which neighbourhoods have the highest concentration of Airbnb listings?
- Which property types dominate the market?
- How are property types distributed across neighbourhoods?

**Key Findings:**

- Houses and apartments dominate the market.
- Broadway and Belltown have the highest listing concentrations.
- Airbnb supply is concentrated in specific neighbourhoods and property categories.

### 6.2 Price Analysis

**Objective:** Identify pricing patterns and the property characteristics associated with higher nightly prices.

Research questions:

- Which months have the highest average nightly prices?
- How do bedrooms, bathrooms and guest capacity relate to nightly prices?
- Which neighbourhoods have the highest nightly prices?

**Key Findings:**

- Nightly prices follow a seasonal pattern, reaching their highest average in July.
- Larger properties generally command higher median nightly prices.
- Briarcliff, Westlake and other selected neighbourhoods show relatively high median prices, although some have limited listing counts.
- Belltown combines a relatively high median nightly price with a substantial number of listings.

### 6.3 Demand & Availability Analysis

**Objective:** Explore guest activity patterns and listing availability.

Research questions:

- How has guest review activity evolved over time?
- Which months show the highest guest review activity?
- Which property types have the lowest listing availability?

**Key Findings:**

- Recorded review activity increased considerably between 2009 and 2015.
- August has the highest number of recorded reviews, indicating stronger summer guest activity.
- Apartments and houses show relatively low average availability over the next 30 days among the main property types.

Review activity is used as an indirect indicator of guest activity, not as a direct measure of bookings or occupancy.

### 6.4 Customer Satisfaction Analysis

**Objective:** Understand guest experiences and identify the factors most frequently associated with customer satisfaction.

Research questions:

- What is the overall distribution of customer review ratings?
- What are the most common themes in customer reviews?
- How do customer ratings vary across different property types?

**Key Findings:**

- Approximately 71.9% of listings have positive review ratings.
- Guest comments frequently highlight location, cleanliness, comfort and positive host interactions.
- Townhouses have the highest average rating among property types with sufficient observations.
- Overall ratings are consistently high across the main property categories.

### 6.5 Exploratory Investment Assessment

**Objective:** Combine market, pricing and customer satisfaction findings to identify potential investment opportunities for further investigation.

Research questions:

- Which neighbourhoods offer attractive combinations of listing prices and market presence?
- Which property types offer a balance between nightly prices and customer ratings?
- Which property characteristics are associated with higher nightly prices and guest review activity?
- Which neighbourhoods and property types should be prioritized for further investment research?

**Key Findings:**

- Belltown and Central Business District stand out for their relatively high median nightly prices and established listing presence.
- Condominiums and apartments show relatively high median nightly prices among property types with sufficient observations.
- Townhouses combine relatively high customer ratings with a moderate median nightly price.
- Properties with more bedrooms, bathrooms and guest capacity generally achieve higher nightly prices.

These findings identify potential opportunities rather than confirmed investment returns.

## 7. Overall Business Insights

The analysis suggests that successful positioning in Seattle's short-term rental market requires consideration of several factors rather than nightly price alone.

Key considerations include:

- **Location:** Neighbourhoods with established Airbnb presence and relatively high nightly prices deserve further investigation.
- **Property type:** Apartments and condominiums offer interesting pricing characteristics, while townhouses show strong guest ratings.
- **Property characteristics:** Larger properties generally command higher nightly prices, although their review activity does not increase proportionally.
- **Customer experience:** Location, cleanliness, comfort and hospitality emerge as important aspects of positive guest feedback.
- **Seasonality:** Guest review activity and nightly prices both show stronger summer patterns.

## 8. Limitations & Future Improvements

The findings should be interpreted in the context of the available data.

- The dataset represents historical market conditions and does not reflect current Airbnb prices or competition.
- Actual booking records and confirmed occupancy rates are not available.
- Calendar availability does not necessarily indicate confirmed bookings or actual occupancy.
- Review activity is an indirect indicator of guest activity and does not represent the total number of bookings.
- The review and listings datasets contain incompatible listing identifiers, preventing reliable neighbourhood-level review analysis.
- Purchase prices, operating expenses, taxes, cleaning costs and platform fees are not included.

**Future improvements:**

- Integrate reliable booking and occupancy data.
- Collect property acquisition prices and operating expenses.
- Estimate potential revenue and calculate ROI.
- Incorporate more recent market data.
- Develop predictive models for pricing and demand.

## 9. Repository Structure

```text
seattle-real-estate-investment-analysis/
│
├── analysis/
│   ├── 1_Market_Structure.ipynb
│   ├── 2_Price_Analysis.ipynb
│   ├── 3_Demand_and_Availability.ipynb
│   ├── 06_Customer_Satisfaction_and_Investment.ipynb
│   └── 07_Investment_Analysis.ipynb
│
├── cleaning/
│   └── Data cleaning notebooks
│
├── data/
│   ├── raw/
│   └── processed/
│
├── presentation/
│
├── .gitignore
└── README.md
```

## 10. Author

**Athina Lampoglou**  
University of Patras – Physics Graduate  
Environmental Physics specialization

## 11. Acknowledgements

This project was developed as part of the Data Science Bootcamp at Big Blue Data Academy.

## 12. Project Status

**Exploratory Data Analysis and exploratory investment assessment completed.**
