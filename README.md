NHL Skater Performance Analysis
Overview
This project analyzes NHL skater statistics to explore what factors best predict a player's goals and points. Using real skater data, the analysis focuses on 5-on-5 play for players with sufficient ice time and builds linear regression models to identify key performance drivers.
Key Questions Explored

What does the distribution of player points and goals look like at 5-on-5?
How well do shot attempts, shots on goal, and expected goals predict actual goals and points?
How does ice time relate to offensive production?

Dataset

- **Source:** [Money Puck](https://moneypuck.com) — NHL skater-level statistics 2024-2025  
- **File:** `skaters.csv`
Filtered to: 5-on-5 situations, players with more than 50 games played

Tools & Technologies

Language: R
Libraries: tidyverse, ggplot2, openintro, GGally
Output: R Markdown knitted to PDF

Analysis Breakdown
1. Exploratory Analysis

Histograms of individual points (I_F_points) and goals (I_F_goals) to understand distributions

2. Summary Statistics

Mean, median, standard deviation, and IQR for both goals and points among qualified skaters

3. Linear Regression Models
Two multiple regression models were built:

Goals Model: Predicts I_F_goals using shot attempts, shots on goal, expected goals, ice time rank, and ice time
Points Model: Predicts I_F_points using the same predictors

4. Residual Diagnostics

Histograms and Q-Q plots of residuals to check model assumptions
Residuals vs. fitted values plots for both models

Files
File Description Hockey_project.Rmd R Markdown source code Hockey_project.pdf Knitted PDF output with full analysis skaters.csv Raw data file
How to Run

Clone this repository
Place skaters.csv in the same folder as the .Rmd file
Update the file path in the loading chunk if needed
Open Hockey_project.Rmd in RStudio and click Knit
