# Project Overview
## Motivation
In a nut shell, this project tried to predict the dish prices for different kitchens on a sharing economy site and then provide some dish pricing recommendations to those kitchens to help them improve their business, because pricing is one of the most important decisions a marketer can make since it is the single greatest lever you have to improve profitability.

Specifically, we want to use machine learning techniques to predict dish prices using dish, kitchen and order information at a large scale, and then provide pricing recommendations to help the kitchens make better pricing strategies and help the business grow.

## Problem Definition
The main problem here is to help the kitchens to decide whether they priced their dishes reasonably and make better pricing decisions for their new dishes. So specifically, the prediction task for this project can be defined as, given a new dish for a specific kitchen, we want to predict its price based on other similar dishes and similar kitchens’ information.

To evaluate the performance of our prediction model, we decided to use RMSE(Root Mean Square Error) as our main metric, which can be interpreted as the standard deviation of the prediction errors, so that we can see how concentrated the data is around the line of best fit.

## Data Overview
The data we have access to for this project is mainly transaction data of Air Kitchen, a sharing economy site, including 2 million users, all transactions and profiles as well as 3 months behavioral log. Overall, we mainly used three datasets, i.e., the dish info dataset(380k records), the kitchen info dataset(165k records), and the order info dataset(1.05 million records).

## Pipeline
There are four main parts of our project, firstly we did some Exploratory Data Analysis for initial feature selection and correlation analysis. Then the main part, model setup and improvement, including model selection, parameter tuning, feature selection, and we also try to use collaborative filtering to get better performance, and also error analysis. Then we tried to integrate all of these and also did some complementary exploration to provide better pricing recommendations.
![](https://drive.google.com/open?id=1wNhzsC34Wwt__yi78zCL0qCWDDpnEfaw)

# Phase One: Exploratory Data Analysis
# Phase Two: Model Fitting
## Part 1: Model Setup and Improvement
## Part 2: Collaborative Filtering
# Phase Three: Model Integration and Performance
# Phase Four: Complimentary Exploration Analysis

# Conclusions & Achievement
