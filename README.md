# Anime Streaming Rating Analysis  
Using Crunchyroll Titles + AniList API Data

This project analyzes anime titles by combining two major datasets:
1. A **Crunchyroll titles CSV** containing publicly available show information  
2. **AniList API data** pulled via GraphQL (ratings, popularity, format, season, episodes)

The goal of the project was to explore:
- How Crunchyroll’s anime library compares to overall anime popularity
- Whether highly rated shows appear on Crunchyroll
- How formats (TV, OVA, Movie) differ in rating/popularity
- How seasonal trends affect ratings and user engagement

In addition, this project demonstrates **real-world data preparation**, including fuzzy title matching, cleaning inconsistent names, merging datasets from multiple sources, and producing meaningful visual insights.

---

## 📁 Project Structure
```
anime-streaming-rating-analysis/
│
├── README.md
├── anime_analysis.ipynb        # Main notebook with all analysis code
├── data/
│   └── titles.csv              # Original Crunchyroll dataset
```
---

## 🔍 What This Project Demonstrates

### **1. External API Integration**
Data was fetched from the **AniList GraphQL API**, providing:
- Title information (romaji/english)
- Anime format (TV, Movie, OVA, etc.)
- Release season & year
- Average score
- Popularity metrics
- Episode count

### **2. Fuzzy Name Matching**
Crunchyroll and AniList use different naming conventions.  
To merge them, the project uses:
- Title cleaning and normalization  
- Removing punctuation and special characters  
- Lowercasing and token comparison  
- FuzzyWuzzy similarity scoring  
- Best-match selection  

This simulates a real analytics scenario where datasets cannot be joined directly.

### **3. Data Cleaning & Preparation**
The notebook performs:
- Duplicate handling  
- Missing value cleanup  
- Joining datasets  
- Creating helpful derived fields (e.g., decade, score categories)

### **4. Exploratory Data Analysis**
Visualizations examine:
- Rating distributions  
- Popularity vs. rating correlations  
- Seasonal release patterns  
- Format-based comparisons  
- Heatmaps, bar charts, and scatterplots  

---

## 📊 Key Findings (Example Summaries)

Fill these with your actual observations:

- Crunchyroll carries titles across a wide range of rating quality.  
- TV series dominate the platform’s anime catalog.  
- Popularity and average rating show a moderate positive relationship.  
- Older anime trend lower in popularity despite strong critical scores.  
- Crunchyroll includes anime from many release seasons, not just recent ones.

---

## 🚀 How to Run the Project

1. Clone the repository  
2. Ensure `titles.csv` is in the root folder  
3. Open `anime_analysis.ipynb`  
4. Run all cells (requires Python + common data libraries)

Libraries used:
- pandas  
- numpy  
- fuzzywuzzy  
- requests  
- matplotlib / seaborn  
- re  

AniList’s API requires **no key**, making it simple to run.

---

## 📦 Data Sources

**Crunchyroll Titles CSV**  
Provided as part of the course project.

**AniList GraphQL API**  
Documentation: https://anilist.github.io/ApiV2-GraphQL-Docs/

---

## 🎓 Purpose of This Project

This project was originally completed for coursework and is included in my GitHub portfolio to demonstrate:

- Real API usage  
- Data cleaning and fuzzy matching  
- Dataset merging  
- Exploratory analysis and visualization  
- Practical analytics problem-solving  

Although it began as a student project, it reflects skills needed in analytics and data engineering roles.

---

## 📣 Notes

This repository focuses on **code and data**, not UI or screenshots.  

The value of the project is in the **cleaning, merging logic, and analysis workflow**.
