# Startups worth more than a billion dollars

**About:** I am Mehrdad, a computer science student in Łódź. This is part of my data analytics portfolio.

## 1. My question
Which industries produce the most "unicorns" (private startups worth at least 1 billion dollars)?

- In which year did the most companies become unicorns?
- How long does it take to become one?

## 2. Data and source
1,074 unicorn companies in April 2022, originally from CB Insights ([copy on GitHub](https://github.com/SebastianMarrero/Unicorn_SQL_Project)).

## 3. Tools
SQL (SQLite), Python, pandas, Matplotlib

## 4. What I did
- Cleaned the values and joined two spellings of the same industry.
- Split one big table into three tables: companies, status and investors.
- Used joins, CTEs and window functions to compare industries and years.
- Found and removed a company with an impossible founding year.

## 5. What I found
**Industries:** fintech has the most unicorns, 224 of 1,074. On average it takes 7 years from the founding year to a value of one billion dollars.

![Industries](images/industries.png)

**Years:** 520 companies, almost half of the list, became unicorns in 2021.

![Years](images/years.png)

**Countries:** more than half are from the USA. There is no company from Poland on this list.


## 6. What was tricky in this project
- Two different companies are called Bolt, so the name cannot be used to join tables. I made an id.
- The average value of an industry can depend on one company, for example Bytedance in artificial intelligence.

## 7. Limits
- Only companies that were still unicorns in April 2022 are on the list.
- The value is an estimate from the last investment.
- After 2022 many startups lost value, so the list looks different today.

## 8. How to run it
```
pip install -r requirements.txt
jupyter notebook unicorns.ipynb
```
Then choose Run All. It also works in Google Colab.

Credit: project idea from [DataCamp](https://www.datacamp.com/blog/data-analytics-projects-all-levels).
