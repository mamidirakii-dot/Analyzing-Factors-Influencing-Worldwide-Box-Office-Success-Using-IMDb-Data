# Analyzing-Factors-Influencing-Worldwide-Box-Office-Success-Using-IMDb-Data
cat << 'EOF' > README.md
# IMDb Box Office Success Analysis

## Overview
This project analyzes factors influencing worldwide box-office success using movie data collected from IMDb. The study explores how attributes such as audience ratings, critics’ scores, runtime, film certification, and directors are associated with worldwide box-office revenue through exploratory data analysis and hypothesis testing.

## Objectives
- Identify key factors affecting worldwide box-office performance
- Analyze the impact of IMDb ratings and Metascores on revenue
- Study the role of movie runtime and certification
- Support insights using statistical analysis

## Data & Methodology
Movie data was scraped from IMDb using Selenium and BeautifulSoup, structured using Pandas, and cleaned through preprocessing techniques. Univariate, bivariate, and multivariate analyses were performed, followed by hypothesis testing to validate observed relationships.

## Key Insights
- IMDb ratings show a significant relationship with worldwide box-office revenue
- PG-13 certified movies tend to achieve higher commercial success
- Runtime has no strong direct impact on box-office performance
- Box-office success is influenced by multiple interacting factors

## Tools Used
Python, Selenium, BeautifulSoup, Pandas, NumPy, Matplotlib
