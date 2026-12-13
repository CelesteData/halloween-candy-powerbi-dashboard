# Counting "Candies" at Halloween — Data Cleaning & Power BI Report

https://github.com/user-attachments/assets/5af0a5f0-c632-47a2-9bba-dce0718a7f27


## Project Overview
This project is an end-to-end data cleaning and business intelligence exercise built on the notoriously messy 2017 Halloween Candy Hierarchy survey dataset. Because the raw file comes from open-ended public survey responses, the primary focus of this work was data quality, standardization, and validation in Microsoft Power Query before designing a clear, readable Power BI report.

## Data Quality & Cleaning in Power Query
Real-world survey data is rarely ready for reporting out of the box. Before building any visuals, I audited the dataset in Power Query to identify and resolve structural and formatting issues that would otherwise skew the results:

* **Missing Value Audit:** Evaluated completeness across demographic fields, identifying roughly 9% empty values across `Age`, `Country`, and `State`.
* **Data Type Validation:** Tracked down and resolved numeric conversion errors in the `Age` column so demographic filtering would function accurately across the full respondent range (ages 4 to 102).
* **Text Standardization & Shaping:** Cleaned inconsistent, free-text survey entries and reshaped the response columns in Power Query so item-level sentiment counts ("Joy" vs. "Despair") could be reliably aggregated and sliced.

## Report Highlights
The exported PDF report (**Counting "Candies" at Halloween**) contrasts the highest- and lowest-rated treats side by side using clean visual hierarchy and interactive slicers for **Going Out?** (Yes/No), **Country**, and **Age**:

* **Top Ten Favorite Candies (Charting Joy):** Led by *Any full-sized candy bar* (1,466), *Reese's Peanut Butter Cups* (1,409), *Kit Kat* (1,364), and *Cash, or other forms of legal tender* (1,361), followed by classics like Twix, Snickers, Peanut M&M's, and Lindt Truffles.
* **Top Ten Hated Candies (Charting Despair):** Led by *Broken glow stick* (1,532), *Real Housewives of Orange County Season 9 Blu-Ray* (1,397), *White Bread* (1,373), and *Gum from baseball cards* (1,371), alongside kale smoothies and dental paraphernalia.

## Tools Used
* **Microsoft Power Query** — Data auditing, error resolution, text standardization, and transformation
* **Microsoft Power BI** — Report design, ranking visuals, and interactive demographic slicers
