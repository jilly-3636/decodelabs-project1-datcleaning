# decodelabs-project1-datcleaning
data-cleaning and preparation
# Project 1: Data Cleaning & Preparation
DecodeLabs Industrial Training Kit — Batch 2026

## Overview
This project cleans a raw e-commerce dataset (1,200+ orders) by identifying
missing values, removing duplicates, and correcting formatting issues, in
order to produce a reliable dataset ready for analysis.

## Dataset
- Source: Dataset_for_Data_Analytics.xlsx
- 1,200 rows, 14 columns
- Fields: OrderID, CustomerID, Product, Quantity, UnitPrice, TotalPrice,
  Date, PaymentMethod, OrderStatus, CouponCode, TrackingNumber,
  ReferralSource, ShippingAddress, ItemsInCart

## What Was Done
1. **Missing values** — identified and handled blanks in CouponCode,
   PaymentMethod, ShippingAddress, and UnitPrice
2. **Duplicates** — checked and removed full-row duplicates and flagged
   conflicting duplicate OrderIDs
3. **Formatting** — standardized date formats, fixed text casing/whitespace
   inconsistencies
4. **Logical consistency checks** — verified TotalPrice = Quantity × UnitPrice
   and ItemsInCart ≥ Quantity
5. **Outlier review** — identified and corrected 3 UnitPrice outliers by
   recalculating from TotalPrice

## Tools Used
Python (pandas, openpyxl) via Jupyter Notebook

## Files
- `clean_data.ipynb` — full cleaning notebook with step-by-step process
- `Dataset_for_Data_Analytics.xlsx` — original raw dataset
- `cleaned_output.xlsx` — final cleaned dataset

## Key Findings
- [X] missing values found and resolved
- [X] duplicate rows removed
- [X] logical inconsistencies corrected
