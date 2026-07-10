# Zomato Restaurant EDA — India Market Analysis

## Project Overview
Exploratory Data Analysis on 8,652 Zomato restaurants across 43 Indian 
cities to help new restaurant owners make data-driven business decisions 
about location, cuisine, and service offerings.

## Tools Used
- Python (Pandas, Matplotlib, Seaborn)
- Jupyter Notebook

## Dataset
- Source: Kaggle — Zomato Restaurants Data
- Size: 8,652 restaurants (India), 43 cities
- Fields: City, Cuisines, Cost, Rating, Online Delivery, Table Booking

## Key Business Questions Answered
1. Which cities have the most restaurants on Zomato?
2. What cuisines are most popular across India?
3. Does higher cost mean better ratings?
4. Do restaurants with online delivery get better ratings?
5. Does table booking availability affect ratings?
6. Which cities have the highest average restaurant ratings?
7. How are restaurant ratings distributed overall?
8. What percentage of restaurants offer online delivery?

## Key Findings
- New Delhi dominates with 5,400+ restaurants — 5x more than 2nd place Gurgaon
- Only 2,423 out of 8,652 restaurants (28%) offer online delivery
- North Indian is the most popular cuisine (3,900+ restaurants)
- Higher cost does NOT guarantee better ratings in India
- Restaurants WITH table booking score higher ratings (3.6 median vs 3.3)
- Secunderabad has the highest average rating (4.47) despite fewer listings
- Cities with fewer but premium restaurants score higher average ratings
- Most restaurants are rated between 3.0 and 3.5 — a very competitive range

## Business Recommendations
- New restaurants should offer table booking — it correlates with higher ratings
- North Indian + Chinese cuisine combo has the largest market opportunity
- South Indian cities (Secunderabad, Bangalore, Hyderabad) have higher 
  quality benchmarks — new entrants need stronger differentiation

## Project Structure
- `zomato_eda.ipynb` — complete EDA notebook with all visualizations
- `charts/` — all 8 saved chart images
- `data/` — zomato.csv and Country-Code.xlsx

## Visualizations
![Top Cities](Zomato-Restaurant-EDA/chart1_top_cities.png)
![Cuisines](Zomato-Restaurant-EDA/chart4_cuisines.png)
![City Ratings](Zomato-Restaurant-EDA/chart7_city_rating.png)
