# Video Game Sales - Exploratory Data Analysis

Exploratory data analysis on the Video Game Sales dataset from Kaggle,
exploring sales trends, regional differences, and genre performance across decades.

---

## Dataset
- **Source:** [Video Game Sales - Kaggle](https://www.kaggle.com/datasets/gregorut/videogamesales)
- **Size:** 16,598 titles | 11 columns

---

## Questions Explored
1. What are the top 10 best-selling games globally?
2. How have global game sales trended over the years?
3. Which genres have the most games released?
4. How are sales distributed across different genres?
5. How do regional sales compare across genres?
6. How have sales trended over the years across all regions?

---

## Key Findings
- **Wii Sports** is the best-selling game of all time with 82.74M global sales
- Global sales peaked around **2008-2009** before declining significantly
- **Action** is the most released genre by a wide margin
- **Platform** games have the highest median sales but also the most outliers
- **North America** dominates sales across almost every genre
- **Japan** shows a unique preference for **Role-Playing** games compared to other regions

---

## Visuals
![Top 10 Games](visuals/top10_games.png)
![Sales Trend by Year](visuals/sales_by_year.png)
![Games per Genre](visuals/games_per_genre.png)
![Sales Distribution by Genre](visuals/sales_distribution_genre.png)
![Regional Sales by Genre](visuals/regional_heatmap.png)
![Regional Sales Trend](visuals/regional_sales_trend.png)

---

## How to Run
1. Clone the repo
   git clone https://github.com/codexyz1/vg-sales-analysis.git

2. Install dependencies
   pip install -r requirements.txt

3. Open the notebook
   jupyter notebook notebooks/vg_sales.ipynb

---

## Tools Used
- Python 3.13
- Pandas
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## About Me
Hi, I'm Abdalla — a Computer Science student at UAEU interested in Data Analysis and AI integration.

- 🔗 [LinkedIn](https://www.linkedin.com/in/abdalla-al-awadhi-53338a221/)
- 🐙 [GitHub](https://github.com/codexyz1)