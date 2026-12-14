# Yelp Data Analysis: Pittsburgh vs Las Vegas

## About the project
This project analyses a Yelp dataset of 600 local businesses in Pennsylvania (PA) and Nevada (NV). The data is stored in three Excel sheets (businesses, cities, states), which I joined with pandas before analysing it and building visualisations.

## Questions answered
1. Do Las Vegas businesses get better star ratings than Pittsburgh ones?
2. Which business category shows the most consistent customer satisfaction, and does its review volume support this trend?

## Main findings
- **Q1:** No. Pittsburgh has a higher average rating (3.72 stars) than Las Vegas (3.40 stars). Pittsburgh also has more businesses in the data (193 vs 133), so the bar heights alone are misleading.
- **Q2:** Breakfast & Brunch shows the most consistent satisfaction (spread of 0.75, average 3.70 stars) and has by far the most reviews per business (about 191). Health & Medical has the highest average (4.09 stars) but the most scattered ratings and the fewest reviews (about 8). Some categories have small samples (10 to 17 businesses), so these results should be read with caution.

## Tools
Python, pandas, numpy, matplotlib, Google Colab

## Files
- `Data_Analysis_Data_manipulation_and_visualisation.ipynb`: the analysis notebook
- `yelp.xlsx`: the dataset (sheets: `yelp_data`, `cities`, `states`)

## How to run
1. Open the notebook in Google Colab.
2. When the upload cell runs, upload `yelp.xlsx` from this repository (the notebook asks for the file each time it is run).
3. Run all cells (`Runtime > Run all`).
