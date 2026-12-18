# Assignments 3 and 4

Section 1

Open the Assignment 3 notebook to see the executed scraping code, previews, missing-value checks, 15 analysis answers and a dashboard for each of the eight tasks in Mid_Sem_Lab_Exam.sec1.pd

| Task | Dataset | Saved rows |
| --- | --- | --- |
| 1 | Cars | 20 |
| 2 | Watches | 16 |
| 3 | Televisions | 22 |
| 4 | Hotels | 20 |
| 5 | Bikes | 58 |
| 6 | Mobiles | 24 |
| 7 | Furniture | 20 |
| 8 | Books | 40 |
| Total | | 220 |

The code scrapes the specified listing pages. Dashboard images are saved in the dashboards folder. Analysis uses the saved CSV data.

Keep both notebooks and the data folder together. Run Assignment 3 from top to bottom to refresh the CSV files. Website content and prices may change. Missing source information stays empty. Some TV card titles are abbreviated by the website. The warranty_text column retains the TV warranty conditions. Bike prices use the displayed rental plan. Hotel prices exclude separately listed taxes. Listings above a page's advertised budget are retained as returned by the source page.

Assignment 4 contains Python code to create the fde_assignment4 schema and eight tables, load the CSVs and compare every inserted row with its source data. It uses source_url as the primary key so reruns update existing listings. The Supabase project was populated using SQL generated from the CSVs. Supabase SQL Editor returned the row counts shown above. The notebook's Python connection cells still require a database URI to run against the live project.

For a direct Python connection, use the Supabase Session pooler URI in the notebook's hidden prompt. Alternatively, set FDE_DATABASE_URL privately. The notebook uses certificate and hostname verification. Connection instructions are available in the [Supabase documentation](https://supabase.com/docs/guides/database/connecting-to-postgres).
