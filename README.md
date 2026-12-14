# 🎵 Chinook Digital Music Store — SQLite Business Analytics

> Multi-table SQL joins, views, window aggregations, and revenue segmentation on the Chinook database.

![SQLite](https://img.shields.io/badge/SQLite-SQL_Analytics-003B57?style=flat-square&logo=sqlite&logoColor=white) ![ERD](https://img.shields.io/badge/Schema-11_Relational_Tables-38BDF8?style=flat-square)

![🎵 Chinook Digital Music Store — SQLite Business Analytics](assets/hero_visual.png)

<details>
<summary>📸 View Original Project Asset</summary>

![Original Asset](ERD.png)

</details>

## 📌 Overview
Answers strategic business questions for a digital music retailer using the relational Chinook SQLite database: identifying top-contributing artists, dominant genres, and highest-value international markets.

## 📊 Key Metrics & Findings
| Metric | Value |
| :--- | :--- |
| **Top Revenue Genre** | Rock ($826.65) |
| **Top Market by Revenue** | USA |
| **SQL Techniques** | 6-table `CREATE VIEW`, `CASE WHEN` contributor tiers, window `SUM()` share rules |
| **Included Artifacts** | Full SQLite DB (`chinook.db`), ERD diagram (`ERD.png`), SQL queries, and visual PDF report |

## 🏗️ Workflow Architecture
```mermaid
flowchart LR
    A[(chinook.db<br/>11 Tables)] --> B[Create Unified View V<br/>6-Table JOIN]
    B --> C[Artist Tiering<br/>CASE Segmentation]
    B --> D[Genre Share & Revenue<br/>Window Aggregation]
    B --> E[Top Global Markets<br/>BillingCountry Rollup]
```

## 🔧 Code Quality & Fixes Applied
- Added data-driven revenue & genre showcase visual directly queried from `chinook.db`.

## 📂 Repository Structure
```text
Music-company-SQLlite/
├── assets/hero_visual.png
├── ERD.png
├── chinook.db
├── sqlite query.TXT
├── SQL Project Submission.pdf
└── README.md
```

## 🚀 Quick Start
```bash
sqlite3 chinook.db < "sqlite query.TXT"
```
