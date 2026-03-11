# Instagram User Analytics

![Power BI](https://img.shields.io/badge/power_bi-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![POSTGRESQL](https://img.shields.io/badge/PostgreSQL-4169E1.svg?style=for-the-badge&logo=PostgreSQL&logoColor=white)
![Microsoft Excel](https://img.shields.io/badge/Microsoft_Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)
![Visual Studio Code](https://img.shields.io/badge/Visual%20Studio%20Code-0078d7.svg?style=for-the-badge&logo=visual-studio-code&logoColor=white)
![GitHub](https://img.shields.io/badge/github-%23121011.svg?style=for-the-badge&logo=github&logoColor=white)

## Project Overview

This project explores and analyzes **user engagement patterns** on Instagram using SQL and Power BI. By querying relational data across users, photos, likes, comments, and hashtags, it uncovers actionable marketing insights and key investor metrics — from identifying loyal users and trending hashtags to detecting bot activity.

---

## Project Structure

```
Instagram-User-Analytics/
|-- README.md                         # Project documentation
|-- query/
|   |-- query.sql                     # Final analytical queries
|-- reports/
|   |-- SQL Analysis Report.pdf       # Analysis report in PDF
|   |-- pbi/                          # Power BI dashboard & assets
|-- src/
|   |-- data/                         # CSV datasets (users, photos, likes, etc.)
|   |-- database.sql                  # Database schema creation
|   |-- preprocessing.sql             # Data preprocessing queries
```

---

## Dataset Information

The project uses a relational dataset modeled after Instagram's core platform data, consisting of **7 interconnected tables**:

| Table | Description |
|-------|-------------|
| **users** | User profiles with registration timestamps |
| **photos** | Photos posted by users with metadata |
| **likes** | User-photo like interactions |
| **comments** | User comments on photos |
| **follows** | Follower-following relationships |
| **tags** | Hashtag definitions |
| **photo_tags** | Many-to-many mapping of photos to hashtags |

---

## Key Analyses Performed

### A) Marketing Insights
1. **Loyal User Identification** — Found the 5 longest-tenured users on the platform.
2. **Inactive User Detection** — Identified users who have never posted a photo, for re-engagement campaigns.
3. **Contest Winner Declaration** — Determined the user with the most likes on a single photo.
4. **Hashtag Research** — Surfaced the top 5 most commonly used hashtags.
5. **Ad Campaign Scheduling** — Analyzed user registration patterns by day of week to optimize ad timing.

### B) Investor Metrics
6. **User Engagement Rate** — Calculated average posts per user and overall photo-to-user ratio.
7. **Bot & Fake Account Detection** — Flagged users who have liked every single photo on the platform.

---

## Tech Stack

- **PostgreSQL** — Database management and analytical querying
- **Power BI** — Interactive dashboard and data visualization
- **Microsoft Excel** — Data exploration and supplementary analysis

---

## Getting Started

1. **Prerequisites:** Install [PostgreSQL](https://www.postgresql.org/download/) and optionally [Power BI Desktop](https://powerbi.microsoft.com/desktop/) to view the dashboard.

2. **Clone the Repository:**
   ```bash
   git clone https://github.com/ankur911gt/Instagram-User-Analytics.git
   ```

3. **Set Up the Database:** Run `src/database.sql` to create the schema, then `src/preprocessing.sql` to load and clean the data from the CSVs in `src/data/`.

4. **Run the Queries:** Execute `query/query.sql` to reproduce all analytical results.

5. **View the Dashboard:** Open the `.pbix` file in `reports/pbi/` using Power BI Desktop.

---

## Conclusion

This project demonstrates how SQL-driven analysis on relational data can uncover actionable marketing insights and key investor metrics from a social media platform. From identifying loyal users and trending hashtags to detecting bot activity, the findings directly support data-driven decision-making for growth and engagement strategies.

## Author
**Ankur Das**
