# Exploring Databricks for AI-Assisted Business Research
How to edit: change the text after each colon. Sections start with "## ". Items in a section start with "- ".
This project uses the short "brief" layout (see diamond-pricing.md). In "Student work", add "- size: wide" to show a result full width.

- type: group
- label: Student group project
- badge: student
- order: 6
- layout: brief
- year: 2026
- image: projects/databricks/covid-dashboard.png
- students: Luca Baltzer, Xavier Ward, and Cole Williams
- footnote: If you are interested in viewing the full PowerPoint presentation, please contact me.
- summary: Can business researchers trust a financial analysis produced with the help of AI? A graduate student team explored Databricks, a cloud platform for data and AI, using WRDS Compustat financial data on restaurant and retail companies. They loaded and cleaned the data, wrote SQL, built notebooks and dashboards, and asked the platform's AI assistant business questions in plain English, then checked its work on their own. Every calculation they checked was correct, but each analysis needed a person to correct the AI's written explanation: a practical lesson in how to use AI tools well.

## Domain knowledge
### What is Databricks?
- text: Databricks is a cloud analytics platform that brings data storage, SQL queries, notebooks, dashboards, and AI tools into one workspace. Its built-in assistant, Genie Code, can write and run code and build dashboards from a question typed in plain English.
- link: https://docs.databricks.com/aws/en/introduction/
- linktext: Read the Databricks overview ↗

### Data source: WRDS Compustat
- text: The team downloaded Compustat North America annual financial data from Wharton Research Data Services (WRDS): 4,412 company-year records for retail and restaurant companies, fiscal years 2010 to 2024, with sales, net income, assets, and liabilities. The file was loaded into Databricks unchanged, then filtered for each question, for example 59 restaurant records for FY2024.

### Demonstration video
- text: A 12-minute screen recording by the team shows how to log in to Databricks and explore its key features: SQL queries, notebooks, dashboards, and the AI assistant.
- link: https://drive.google.com/file/d/1iXHwiAURP7OHe66T1dxrSsqMw5AXxdkv/view
- linktext: Watch the video ↗

## Research question
- How well can AI turn financial data into reliable business insights? The team tested Databricks on three business tasks: reviewing restaurant balance sheets, benchmarking big-box retail competitors, and asking whether COVID-19 caused a temporary shock or a lasting shift in retail sales. For each task they judged the usefulness of the output, recalculated the numbers independently, and recorded where human judgment was still needed.

## Student work
- intro: Selected visuals from the team's final presentation, captured in their Databricks workspace.

### Inspecting the raw data
- text: Before asking the AI anything, the team checked the WRDS file in the SQL editor: 4,412 rows, no missing assets, 15 missing liabilities, and no duplicate company-years.
- image: projects/databricks/sql-data-checks.png
- size: wide

### From raw data to analysis-ready tables
- text: Following the layered structure Databricks recommends, the team kept the raw file, built a restaurant-only table, and added a final table with readable column names and financial ratios. Clear column names help the AI assistant choose the right calculations.
- image: projects/databricks/catalog-tables.png
- size: side

### Which restaurants need a closer look?
- text: Left: FY2024 liabilities-to-assets ratios for 59 restaurant companies; 16 report liabilities above assets. Right: the ten largest increases from FY2019 to FY2024, led by Red Robin (+42 percentage points). These ratios flag companies for further review; they do not predict bankruptcy.
- images: projects/databricks/leverage-fy2024.png, projects/databricks/leverage-increases.png
- size: wide

### Independent check: a hidden filter
- text: The team recalculated the AI's numbers in Python. The math matched, but in this query the AI had added filters on its own that dropped 41 company-years with missing cost data. That turned a flat industry gross margin (31.9% in 2010, 32.0% in 2024) into an apparent upward trend.
- image: projects/databricks/hidden-filter-sql.png
- size: side

### Correct numbers, explanations to check
- text: Across all three tasks, every recalculated value matched, yet each task needed a person to correct the AI's written explanation.
- image: projects/databricks/reliability-table.png
- size: wide

### COVID-19: shock or lasting shift?
- text: An AI-built dashboard compares actual sector sales (blue) with a trend fitted to 2014–2019 (orange). Online sales were still about 23% above trend in 2024, while family clothing stores returned to trend by 2021.
- image: projects/databricks/covid-dashboard.png
- size: wide

## Key takeaways
- Speed: from one plain-English question, Databricks produced multi-step SQL, results, and charts in minutes, all in one workspace, and every calculation the team checked was correct.
- Judgment: correct numbers did not guarantee a correct story. In one summary the AI wrote that Fat Brands was already above 100% in 2019, while its own table showed 93.5%. Hidden filters, a sector total driven mostly by one company, and companies leaving the sample also changed what the results seemed to say.
- Advice for new users: start with a small, familiar dataset, read the generated SQL before the explanation, check which companies are counted in each total, and approve the AI's actions by hand.
- Conclusion: AI sped up the team's analysis, but human review remained essential to reliable insights.

## For instructors
- This project can be adapted to other datasets, industries, or AI-assisted analytics platforms. Detailed assignment instructions are available on request, and you are welcome to contact me.
