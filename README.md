# Food-Delivery-Data-Integration-Analysis

This repository contains our hackathon submission for the Innomatics Lab Internship.

The project focuses on integrating multi-format data sources and preparing an analysis-ready dataset.

## 📂 Data Sources
- orders.csv – Transactional data
  
- users.json – User master data
  
- restaurants.sql – Restaurant master data
  
## 🔗 Data Integration
- Performed Left Joins to retain all orders
  
- orders.user_id → users.user_id
  
- orders.restaurant_id → restaurants.restaurant_id
  

## 📊 Analysis Scope
- Order trends & revenue patterns
- User behavior & membership impact
- City-wise and cuisine-wise performance

 ## 📁 Output
final_food_delivery_dataset.csv – Consolidated dataset

Contains:

- Order details
- User information
- Restaurant information

## 📓 Notebook
food_delivery_analysis.ipynb
- Includes data loading, merging logic, and exploratory analysis.

## 🚀 How to Use
- Clone the repository
- Open food_delivery_analysis.ipynb
- Run all cells to reproduce the final dataset and analysis
