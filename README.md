# Café Sales Dashboard: 10,000 Orders in Excel

## Overview
An Excel dashboard built on 10,000 café transactions ($88,952 in revenue). The raw data was cleaned in PostgreSQL first, then analysed and presented here so an owner can see how the business is doing and filter it themselves.

## View the dashboard
- [Excel dashboard (OneDrive)](https://1drv.ms/x/c/f397b496bd5cbbd3/IQCcb1l9IeD-T4J2F5Zt1QB9AarHoPe-fmoC6EDADXnitp4?e=TBUJwZ)
- [Looker Studio version](https://datastudio.google.com/s/p9mWXOCa5us)

## Tools
- Excel: pivot tables, slicers, combination charts
- PostgreSQL (pgAdmin4): data cleaning and analysis, in separate repos on my GitHub
- Looker Studio: the executive version of the dashboard

## What the dashboard shows
- **Headline numbers:** $88,952 revenue, 10,000 orders, $8.90 average order.
- **Which products matter:** a Pareto chart of revenue by product, with a cumulative percentage line. Salad is the top seller at $19,050, followed by Sandwich and Smoothie.
- **When people buy:** a monthly revenue trend and revenue by day of the week.
- **How people spend:** orders grouped into low, medium and high spend.
- **Six slicers:** month, day, item, location (instore or takeaway), payment method and spend category, so anyone can filter the numbers without asking for a new report.

## Why it's useful
The owner can see which items bring in the money, which days are busiest and how customers pay. They can use that to decide what to stock and how to plan staffing.

## About
Built by Muideen Abiodun Ogunlowo, Ibadan, Nigeria (WAT, UTC+1).
Email: ogunlowomuideenabiodun@gmail.com
