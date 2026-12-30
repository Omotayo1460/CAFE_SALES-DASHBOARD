# Café Sales Dashboard: 9,540 Orders in Excel

## Overview

An Excel dashboard built on **9,540 validated café transactions** (**$84,787** in revenue). The raw data (10,000 orders) was cleaned in PostgreSQL first, then analysed and presented here so an owner can see how the business is doing and filter it themselves.

> **Data Cleaning Note:** 460 rows (4.6%) with missing transaction dates were excluded from analysis (revised from 10,000 raw orders / $88,952 to 9,540 dated orders / $84,787).

## View the dashboard

* **Excel dashboard** (OneDrive)
* **Looker Studio version**

## Tools

* **Excel:** pivot tables, slicers, combination charts
* **PostgreSQL (pgAdmin4):** data cleaning and analysis, in separate repos on my GitHub
* **Looker Studio:** the executive version of the dashboard

## What the dashboard shows

* **Headline numbers:** $84,787 revenue, 9,540 orders, $8.89 average order (28,721 items sold).
* **Which products matter:** a Pareto chart of revenue by product, with a cumulative percentage line. Salad is the top seller [check: update if it changed from $19,050], followed by Sandwich and Smoothie.
* **When people buy:** a monthly revenue trend and revenue by day of the week.
* **How people spend:** orders grouped into low, medium and high spend.
* **Six slicers:** month, day, item, location (instore or takeaway), payment method and spend category, so anyone can filter the numbers without asking for a new report.

## Why it's useful

The owner can see which items bring in the money, which days are busiest and how customers pay. They can use that to decide what to stock and how to plan staffing.

## About

Built by Muideen Abiodun Ogunlowo, Ibadan, Nigeria (WAT, UTC+1).  
Email: ogunlowomuideenabiodun@gmail.com
```

