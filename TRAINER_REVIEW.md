> Posted by trainer (yagna247ai-star) on 2026-12-16 — your individual SQL Assessment v4.1 result. Please read the findings and fix the items listed.

# SQL Assessment Review — Sree Laxmi. K (`skarnaty`)

- **Repository:** https://github.com/skarnaty/Assessments
- **Assessment Spec & Key:** AI Accelerator Hub – SQL Assessment v4.1 (32 questions, 100 marks; expanded from the earlier 25-question plan per official trainer key `AIAH_SQL_Assessment_Answer_Key_TRAINER_ONLY_v4_1.docx`)
- **Primary File Reviewed:** `Sql/Output/AIAH_SQL_Assessment_Student_Paper_v4_1_Sree_Laxmi.docx`
- **Engine Declared & Used:** `SQLite 3.46.1` (filled cleanly on cover sheet: `Name: Sree Laxmi. K`, `Batch: AI Powered Data Analytics`, `Date: 12-12-2026`)
- **Reviewed On:** 2026-12-16 (IST) via read-only GitHub API + live execution in SQLite 3.37.0 (no repo cloned; no pushes, comments, or PRs made)

## Score Summary

| Section | Marks Awarded | Max Marks | Notes |
| --- | ---: | ---: | --- |
| Section A — Foundations (Q1–Q6) | 9 | 9 | Perfect 9/9 including clean DDL with all constraints |
| Section B — Core SQL (Q7–Q25) | 30 | 42 | Lost marks on Q11–Q17, Q21–Q22, Q24 (edge cases, typos, `FULL JOIN`) |
| Section C — Big Analytics (Q26–Q32) | 47 | 49 | Minor label casing on Q26 (`First Month`) and missing tie-breaker on Q29 |
| **Total** | **86** | **100** | **86% — PASS** (suggested pass mark: 40%) |

**Overall One-Line Feedback:** Most clearly authentic, independently written submission (86/100, perfect Section A, strong Section C); tighten boundary operators (`>=`), `DISTINCT`, `GROUP BY` keys, tie-breakers, and exact output formatting.

## Repository Status (Read-Only GitHub API Check)

- **Visibility / Default Branch:** Public / `main`
- **Created:** `2026-12-11T06:29:47Z` (2026-12-11 11:59:47 IST)
- **Last Push:** `2026-12-12T06:07:55Z` (2026-12-12 11:37:55 IST) — earliest submission among all 5 students
- **Total Commits:** 3
- **Commits:**
  - `a32bb15` — 2026-12-12 11:25:13 IST — `Sree Laxmi` — `Added the Answers to the Sql Assignment`
  - `51bd928` — 2026-12-11 12:22:55 IST — `skarnaty` — `Add initial README with project description`
  - `2171a20` — 2026-12-11 12:18:27 IST — `skarnaty` — `Initial Commit after adding Assignment files`
- **Files in Repo:**
  - `README.md` (93 B)
  - `Sql/Input/AIAH_SQL_Assessment_Student_Paper_v4_1.docx` (45,178 B)
  - `Sql/Input/AIAH_SQL_Sample_Data_v4_1_MySQL.sql` (4,732 B)
  - `Sql/Input/AIAH_SQL_Sample_Data_v4_1_SQLite.sql` (4,702 B)
  - `Sql/Output/AIAH_SQL_Assessment_Student_Paper_v4_1_Sree_Laxmi.docx` (45,167 B, SHA-256 `9d0c1ad2d636...`)
- **Document Provenance Note:** `.docx` metadata shows `revision: 13`, `TotalTime: 663` min (~11 hours working directly in the official student paper template), `lastModifiedBy: LENOVO`, full student header filled in. Consistent human SQLite voice across Sections A, B, and C — **zero integrity flags**.

## Ranked Findings (Most Severe First)

1. **[High] Q14 — Stray semicolon before `ORDER BY` breaks execution (`...Sree_Laxmi.docx`, Q14)**
   - **What goes wrong:** Wrote `where T.Channel='UPI' AND T.Status='Success';` followed by `ORDER by T.Transaction_ID;` as a separate statement.
   - **Concrete failure scenario:** Live execution in SQLite 3.37.0 fails (`You can only execute one statement at a time`), and `ORDER BY` alone is a syntax error.
2. **[High] Q16(b) — Used `FULL Join` directly instead of the required Day 6 workaround (`...Sree_Laxmi.docx`, Q16)**
   - **What goes wrong:** Question explicitly states: *"Neither MySQL nor older SQLite has a FULL JOIN keyword; use the Day 6 workaround."* Student wrote `from Leads L FULL Join Customers C`.
   - **Concrete failure scenario:** Fails in SQLite 3.37.0 (`RIGHT and FULL OUTER JOINs are not currently supported`) and in MySQL 8.0 (even though student's local SQLite 3.46.1 supports `FULL JOIN`).
3. **[High] Q21 — Wrong boundary operators (`>` vs `>=`), wrong case `'LOW'`, and column typo `'Bsnd'` (`...Sree_Laxmi.docx`, Q21)**
   - **What goes wrong:** Wrote `Current_Balance > 300000` (should be `>=`), `> 100000` (should be `>=`), `'LOW'` (should be `'Low'`), and alias `'Bsnd'` (should be `Band`).
   - **Concrete failure scenario:** Executed live in SQLite 3.37.0 -> Account `110` (`Current_Balance = 300000`) is misclassified as `'Medium'` instead of `'High'`, and column header is `'Bsnd'`.
4. **[High] Q11 — Forgot `DISTINCT` in `count(City)` (`...Sree_Laxmi.docx`, Q11)**
   - **What goes wrong:** Wrote `count(City) as Cities` instead of `count(DISTINCT City)`.
   - **Concrete failure scenario:** Executed live in SQLite 3.37.0 -> returned `Cities = 10` (total non-null rows) instead of `4` distinct cities.
5. **[Medium] Q15 — `GROUP BY A.Customer_ID` collapses zero-account customers (`...Sree_Laxmi.docx`, Q15)**
   - **What goes wrong:** Grouped by the right-hand `LEFT JOIN` key (`A.Customer_ID`), which is `NULL` for every customer with no account.
   - **Concrete failure scenario:** Verified live by inserting a 2nd accountless customer (`Customer_ID = 11`): query returned 10 rows instead of 11 because both `NULL` rows merged into one group.
6. **[Medium] Q13 — Strict `>` instead of `>= 5` (`...Sree_Laxmi.docx`, Q13)**
   - **What goes wrong:** Wrote `HAVING Txns > 5` instead of `>= 5` ("at least 5").
   - **Concrete failure scenario:** Passes on sample data only because counts are 10, 7, 6; any channel with exactly 5 Success transactions is wrongly dropped.
7. **[Medium] Q17 — Missing `DISTINCT` and `ORDER BY Customer_Name` (`...Sree_Laxmi.docx`, Q17)**
   - **What goes wrong:** Joined `Customers` to `Accounts` without `DISTINCT` and omitted `ORDER BY Customer_Name`.
   - **Concrete failure scenario:** If any customer has two accounts above the average balance, they appear twice; if a higher `Customer_ID` has an earlier alphabetical name, sort order fails.
8. **[Medium] Q24 — Wrong `Label` spacing (`'-'`), wrong replacement case (`'Hyd'`), and no `ORDER BY` (`...Sree_Laxmi.docx`, Q24)**
   - **What goes wrong:** Used `Lead_Name||"-"||City` (missing spaces around `-`) and `'Hyd'` instead of `'HYD'`.
   - **Concrete failure scenario:** Executed live in SQLite 3.37.0 -> returned `'Asha Rao-Hyderabad'` and `'Hyd'` instead of `'Asha Rao - Hyderabad'` and `'HYD'`.
9. **[Low] Missing tie-breakers & minor casing/portability issues (Q12, Q22, Q26, Q29, Q30)**
   - **What goes wrong:** Q12 omits `City` in `GROUP BY`; Q22 omits `, Account_ID` in `ROW_NUMBER()`; Q26 writes `'First Month'` instead of `'First month'`; Q29 omits `, T.Transaction_ID DESC` tie-breaker; Q30 selects bare `A.Account_ID` with `GROUP BY C.Customer_ID`.
   - **Concrete failure scenario:** Q12 merges same-named leads from different cities; Q22/Q29 produce non-deterministic winners on tied balances/same-day transactions; Q26 fails exact-string match on `'First month'`.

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
| Q18 | 2 / 2 | ✅ Met | SQLite 3.37.0 run | Exact 2 rows. |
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

## Verification Scope

- **Checked:** All 27 SQL queries (Q6–Q32) executed live in **SQLite 3.37.0** against `AIAH_SQL_Sample_Data_v4_1_SQLite.sql` with `PRAGMA foreign_keys = ON`, plus edge-case test on Q15.
- **Not checked:** SQLite 3.46.1 (student's local version) was not run directly; SQLite 3.37.0 matches the official key's test runtime and catches the non-compliant `FULL JOIN` in Q16(b).

## Verdict

**Ready with fixes (Pass — 86/100; authentic independent work, clear coaching roadmap on boundary operators, `GROUP BY`, and tie-breakers).**
