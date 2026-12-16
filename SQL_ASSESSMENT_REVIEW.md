# SQL Assessment v4.1 — Review Report (Sree Laxmi. K)

- **Repository:** https://github.com/skarnaty/Assessments
- **Assessment:** AI Accelerator Hub – SQL Assessment (v4.1) — 32 questions, 100 marks
- **File Reviewed:** `Sql/Output/AIAH_SQL_Assessment_Student_Paper_v4_1_Sree_Laxmi.docx`
- **Engine:** SQLite 3.46.1 (clearly declared on cover sheet)
- **Reviewed On:** 2026-12-16 (IST)

## Score Summary

| Section | Marks Awarded | Max Marks | Notes |
| --- | ---: | ---: | --- |
| Section A — Foundations (Q1–Q6) | 9 | 9 | Perfect 9/9 including clean DDL with all constraints |
| Section B — Core SQL (Q7–Q25) | 30 | 42 | Lost marks on Q11–Q17, Q21–Q22, Q24 (edge cases, typos, `FULL JOIN`) |
| Section C — Big Analytics (Q26–Q32) | 47 | 49 | Minor label casing on Q26 (`First Month`) and missing tie-breaker on Q29 |
| **Total** | **86** | **100** | **86% — PASS** (pass mark: 40%) |

**Overall Feedback:** Strong, well-documented independent SQLite submission (86/100, perfect Section A, 47/49 on Section C); focus next on boundary operators (`>=`), `DISTINCT`, `GROUP BY` keys, tie-breakers, and exact output formatting.

## Section-by-Section Review

- **Section A — Foundations (9/9):** Perfect score. All 5 MCQs (Q1–Q5) are right and Q6 DDL passed every live SQLite constraint check (`PRIMARY KEY`, `NOT NULL`, `UNIQUE`, `DEFAULT 'Hyderabad'`, `FOREIGN KEY`, and parent-before-child order).
- **Section B — Core SQL (30/42):** Good grasp of core filtering (Q7–Q10), subqueries/EXISTS (Q18–Q19), `UNION` (Q20), `LAG`/`LEAD` (Q23), and SQLite date math (Q25). Lost 12 marks across 10 precision gaps: Q11 forgot `DISTINCT` in `count(City)`; Q12 omitted `City` in `GROUP BY`; Q13 used `>` instead of `>= 5`; Q14 had a stray `;` before `ORDER BY`; Q15 grouped by `A.Customer_ID` (merges multiple accountless customers); Q16(b) used `FULL Join` instead of the required Day 6 workaround; Q17 omitted `DISTINCT` and `ORDER BY`; Q21 used `>` instead of `>=` (misclassifying `300000` as `Medium`), `'LOW'`, and column typo `'Bsnd'`; Q22 missed `, Account_ID` tie-breaker; Q24 missed spaces around `'-'`, wrote `'Hyd'` instead of `'HYD'`, and omitted `ORDER BY`.
- **Section C — Big Analytics (47/49):** Very strong finish — Q27, Q28, Q30, Q31, and Q32 all passed cleanly with exact outputs! Lost only 2 marks: Q26 capitalized `'First Month'` instead of `'First month'`, and Q29 omitted `, T.Transaction_ID DESC` as the same-day tie-breaker in `ROW_NUMBER()`.

## Top Priority Fixes

1. **Q14 (Stray semicolon):** Remove the semicolon `;` after `T.Status = 'Success'` so `ORDER BY T.Transaction_ID` is part of the same statement.
2. **Q16(b) (Required Day 6 workaround):** Replace `FULL JOIN` with the Day 6 `LEFT JOIN ... UNION ... LEFT JOIN` workaround so the query runs on MySQL 8.0 and older SQLite versions as requested.
3. **Q21 (Boundaries, casing & alias typo):** Use `>= 300000` and `>= 100000` (so balance `300000` is `'High'`, not `'Medium'`), `'Low'` instead of `'LOW'`, and `AS Band` instead of `'Bsnd'`.
4. **Q11 (Missing `DISTINCT`):** Use `COUNT(DISTINCT City)` so `Cities` returns `4` instead of `10`.
5. **Q15 (`GROUP BY` key):** Group by `C.Customer_ID, C.Customer_Name` (left table), not `A.Customer_ID` (which collapses multiple accountless customers into one `NULL` group).
6. **Q13 & Q17 (Edge-case precision):** Use `HAVING Txns >= 5` in Q13, and add `DISTINCT` + `ORDER BY Customer_Name` in Q17.
7. **Q24, Q22, Q26, Q29 (Formatting & tie-breakers):** In Q24 use `' - '` (with spaces), `'HYD'`, and `ORDER BY Lead_ID`; in Q22 add `, Account_ID` to `ROW_NUMBER()`; in Q26 use `'First month'`; in Q29 add `, T.Transaction_ID DESC` to `ROW_NUMBER()`.

## Question-by-Question Verification (All 32 Questions)

| Q# | Marks | Status | Verification | One-Line Feedback |
| --- | ---: | --- | --- | --- |
| Q1 | 1 / 1 | ✅ Met | Reasoned vs key | Correct (`C. Predictive: what may happen`). |
| Q2 | 1 / 1 | ✅ Met | Reasoned vs key | Correct (`Clean` / A). |
| Q3 | 1 / 1 | ✅ Met | Reasoned vs key | Correct (`C. JSON`). |
| Q4 | 1 / 1 | ✅ Met | Reasoned vs key | Correct (`B` — INSERT rejected with foreign-key error). |
| Q5 | 1 / 1 | ✅ Met | Reasoned vs key | Correct (`D` — junction table `Enrolments`). |
| Q6 | 4 / 4 | ✅ Met | SQLite 3.37.0 DDL | Clean DDL; PKs, `NOT NULL`, `UNIQUE`, `DEFAULT 'Hyderabad'`, FK, and order all verified. |
| Q7 | 1 / 1 | ✅ Met | SQLite 3.37.0 run | Exact 2 rows (`Hyderabad`, `Mumbai`). |
| Q8 | 2 / 2 | ✅ Met | SQLite 3.37.0 run | Exact 3 rows sorted by `Customer_Name`. |
| Q9 | 2 / 2 | ✅ Met | SQLite 3.37.0 run | Exact 3 rows (tip: use single quotes `'Success'` instead of `"Success"` for standard SQL portability). |
| Q10 | 1 / 1 | ✅ Met | SQLite 3.37.0 run | Exact 3 rows with `IS NULL`. |
| Q11 | 1 / 2 | ⚠️ Partial | SQLite 3.37.0 run | `All_Rows` and `With_Email` correct, but `count(City)` missed `DISTINCT` (returned `10` instead of `4`). |
| Q12 | 1 / 2 | ⚠️ Partial | SQLite 3.37.0 run | Returns `('Kiran Patel', 'Pune', 2)` on sample data, but omits `City` in `GROUP BY`. |
| Q13 | 2 / 3 | ⚠️ Partial | SQLite 3.37.0 run | Aggregates right, but `HAVING Txns > 5` drops channels with exactly 5 txns (should be `>= 5`). |
| Q14 | 1 / 2 | ⚠️ Partial | SQLite 3.37.0 run | Joins and filters right, but stray `;` before `ORDER BY` breaks query execution. |
| Q15 | 2 / 3 | ⚠️ Partial | SQLite 3.37.0 run | `LEFT JOIN` and `COALESCE` right, but `GROUP BY A.Customer_ID` merges multiple accountless customers. |
| Q16 | 1 / 3 | ⚠️ Partial | SQLite 3.37.0 run | Part (a) exact 8 rows (1/1); part (b) used `FULL Join` instead of required Day 6 workaround (0/2). |
| Q17 | 1 / 2 | ⚠️ Partial | SQLite 3.37.0 run | Subquery logic right, but missing `DISTINCT` and `ORDER BY Customer_Name`. |
| Q18 | 2 / 2 | ✅ Met | SQLite 3.37.0 run | Exact 2 rows using `EXISTS`. |
| Q19 | 3 / 3 | ✅ Met | SQLite 3.37.0 run | Exact 2 rows using correlated subquery. |
| Q20 | 2 / 2 | ✅ Met | SQLite 3.37.0 run | Both part (a) 7 rows and part (b) `9 rows (2 duplicates)` correct. |
| Q21 | 1 / 2 | ⚠️ Partial | SQLite 3.37.0 run | `CASE` structure right, but used `>` instead of `>=` (mislabels 300000 as `Medium`), `'LOW'`, and typo `'Bsnd'`. |
| Q22 | 1 / 2 | ⚠️ Partial | SQLite 3.37.0 run | Window functions right, but omitted `, Account_ID` tie-breaker in `ROW_NUMBER()`. |
| Q23 | 2 / 2 | ✅ Met | SQLite 3.37.0 run | Exact 7 rows using `LAG`, `LEAD`, and `Amount_Change`. |
| Q24 | 1 / 3 | ⚠️ Partial | SQLite 3.37.0 run | `Label` missed spaces around `-`, `Short_City` used `'Hyd'` instead of `'HYD'`, and omitted `ORDER BY`. |
| Q25 | 3 / 3 | ✅ Met | SQLite 3.37.0 run | Exact 3 rows using SQLite `strftime`, `julianday`, and `date`. |
| Q26 | 6 / 7 | ⚠️ Partial | SQLite 3.37.0 run | Exact numbers and 2-CTE `LAG` pipeline, but label `'First Month'` capitalized `'M'` instead of `'First month'`. |
| Q27 | 7 / 7 | ✅ Met | SQLite 3.37.0 run | Exact 5 rows (used `RANK()` with alphabetical tie-breaker; minor alias case `Total_success`). |
| Q28 | 8 / 8 | ✅ Met | SQLite 3.37.0 run | Exact 10 rows including `Inactive` customers and `RANK()`. |
| Q29 | 6 / 7 | ⚠️ Partial | SQLite 3.37.0 run | Exact 10 rows on sample data, but omitted `, T.Transaction_ID DESC` same-day tie-breaker in `ROW_NUMBER()`. |
| Q30 | 7 / 7 | ✅ Met | SQLite 3.37.0 run | Exact 3 rows using `NOT EXISTS` (tip: drop bare `A.Account_ID` in CTE for non-SQLite portability). |
| Q31 | 6 / 6 | ✅ Met | SQLite 3.37.0 run | Exact 4 cohort rows without double-counting customers. |
| Q32 | 7 / 7 | ✅ Met | SQLite 3.37.0 run | Exact 20 rows with month share, rank, and running total windows. |

## Verification Method

- All 27 SQL queries (Q6–Q32) were executed live in **SQLite 3.37.0** against the official v4.1 sample database with `PRAGMA foreign_keys = ON`, including an edge-case check on Q15.

## Verdict

**PASS — 86/100** *(Clean independent work; review the priority fixes above to reach 95+.)*
