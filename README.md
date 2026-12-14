# sql50_solutions

MySQL 8.0 solutions to LeetCode's [SQL 50](https://leetcode.com/studyplan/top-sql-50/) study plan, grouped by the plan's seven topics.
Each file starts with the problem's schema and prompt in a comment, followed by the query.

**Dialect:** MySQL 8.0 (window functions, `DATE_FORMAT`, `DATEDIFF`, `GROUP_CONCAT`, `REGEXP`, multi-table `DELETE`).
Integer division matters: in MySQL `1/3` is `0.3333`, in SQLite/PostgreSQL it is `0`, so several answers differ on other engines.

## Problems

| # | LeetCode | Problem | Difficulty | Topic folder | Approach |
|---|---|---|---|---|---|
| 01 | 1757 | [Recyclable and Low Fat Products](https://leetcode.com/problems/recyclable-and-low-fat-products/) | Easy | [`basic_selects`](basic_selects/01.sql) | WHERE with two equality filters |
| 02 | 584 | [Find Customer Referee](https://leetcode.com/problems/find-customer-referee/) | Easy | [`basic_selects`](basic_selects/02.sql) | `IS NULL OR <>` (NULL-safe filter) |
| 03 | 595 | [Big Countries](https://leetcode.com/problems/big-countries/) | Easy | [`basic_selects`](basic_selects/03.sql) | WHERE with OR |
| 04 | 1148 | [Article Views I](https://leetcode.com/problems/article-views-i/) | Easy | [`basic_selects`](basic_selects/04.sql) | DISTINCT + ORDER BY |
| 05 | 1683 | [Invalid Tweets](https://leetcode.com/problems/invalid-tweets/) | Easy | [`basic_selects`](basic_selects/05.sql) | CHAR_LENGTH |
| 06 | 1378 | [Replace Employee ID With The Unique Identifier](https://leetcode.com/problems/replace-employee-id-with-the-unique-identifier/) | Easy | [`basic_joins`](basic_joins/06.sql) | LEFT JOIN |
| 07 | 1068 | [Product Sales Analysis I](https://leetcode.com/problems/product-sales-analysis-i/) | Easy | [`basic_joins`](basic_joins/07.sql) | JOIN |
| 08 | 1581 | [Customer Who Visited but Did Not Make Any Transactions](https://leetcode.com/problems/customer-who-visited-but-did-not-make-any-transactions/) | Easy | [`basic_joins`](basic_joins/08.sql) | anti-join (LEFT JOIN ... IS NULL) + GROUP BY |
| 09 | 197 | [Rising Temperature](https://leetcode.com/problems/rising-temperature/) | Easy | [`basic_joins`](basic_joins/09.sql) | self-join on DATEDIFF = 1 |
| 10 | 1661 | [Average Time of Process per Machine](https://leetcode.com/problems/average-time-of-process-per-machine/) | Easy | [`basic_joins`](basic_joins/10.sql) | self-join start/end rows + AVG |
| 11 | 577 | [Employee Bonus](https://leetcode.com/problems/employee-bonus/) | Easy | [`basic_joins`](basic_joins/11.sql) | LEFT JOIN + NULL-aware filter |
| 12 | 1280 | [Students and Examinations](https://leetcode.com/problems/students-and-examinations/) | Easy | [`basic_joins`](basic_joins/12.sql) | CROSS JOIN skeleton + LEFT JOIN counts |
| 13 | 570 | [Managers with at Least 5 Direct Reports](https://leetcode.com/problems/managers-with-at-least-5-direct-reports/) | Medium | [`basic_joins`](basic_joins/13.sql) | self-join + GROUP BY/HAVING |
| 14 | 1934 | [Confirmation Rate](https://leetcode.com/problems/confirmation-rate/) | Medium | [`basic_joins`](basic_joins/14.sql) | AVG of boolean + IFNULL |
| 15 | 620 | [Not Boring Movies](https://leetcode.com/problems/not-boring-movies/) | Easy | [`basic_aggregate_functions`](basic_aggregate_functions/15.sql) | modulo filter + ORDER BY |
| 16 | 1251 | [Average Selling Price](https://leetcode.com/problems/average-selling-price/) | Easy | [`basic_aggregate_functions`](basic_aggregate_functions/16.sql) | range join + weighted average |
| 17 | 1075 | [Project Employees I](https://leetcode.com/problems/project-employees-i/) | Easy | [`basic_aggregate_functions`](basic_aggregate_functions/17.sql) | JOIN + AVG |
| 18 | 1633 | [Percentage of Users Attended a Contest](https://leetcode.com/problems/percentage-of-users-attended-a-contest/) | Easy | [`basic_aggregate_functions`](basic_aggregate_functions/18.sql) | scalar subquery denominator |
| 19 | 1211 | [Queries Quality and Percentage](https://leetcode.com/problems/queries-quality-and-percentage/) | Easy | [`basic_aggregate_functions`](basic_aggregate_functions/19.sql) | AVG of ratio + conditional AVG |
| 20 | 1193 | [Monthly Transactions I](https://leetcode.com/problems/monthly-transactions-i/) | Medium | [`basic_aggregate_functions`](basic_aggregate_functions/20.sql) | DATE_FORMAT + conditional SUM |
| 21 | 1174 | [Immediate Food Delivery II](https://leetcode.com/problems/immediate-food-delivery-ii/) | Medium | [`basic_aggregate_functions`](basic_aggregate_functions/21.sql) | ROW_NUMBER for first order |
| 22 | 550 | [Game Play Analysis IV](https://leetcode.com/problems/game-play-analysis-iv/) | Medium | [`basic_aggregate_functions`](basic_aggregate_functions/22.sql) | first-login subquery + LEFT JOIN on next day |
| 23 | 2356 | [Number of Unique Subjects Taught by Each Teacher](https://leetcode.com/problems/number-of-unique-subjects-taught-by-each-teacher/) | Easy | [`sorting_and_grouping`](sorting_and_grouping/23.sql) | COUNT(DISTINCT) |
| 24 | 1141 | [User Activity for the Past 30 Days I](https://leetcode.com/problems/user-activity-for-the-past-30-days-i/) | Easy | [`sorting_and_grouping`](sorting_and_grouping/24.sql) | date window + COUNT(DISTINCT) |
| 25 | 1070 | [Product Sales Analysis III](https://leetcode.com/problems/product-sales-analysis-iii/) | Medium | [`sorting_and_grouping`](sorting_and_grouping/25.sql) | row-constructor IN with MIN(year) |
| 26 | 596 | [Classes More Than 5 Students](https://leetcode.com/problems/classes-more-than-5-students/) | Easy | [`sorting_and_grouping`](sorting_and_grouping/26.sql) | GROUP BY/HAVING |
| 27 | 1729 | [Find Followers Count](https://leetcode.com/problems/find-followers-count/) | Easy | [`sorting_and_grouping`](sorting_and_grouping/27.sql) | GROUP BY + ORDER BY |
| 28 | 619 | [Biggest Single Number](https://leetcode.com/problems/biggest-single-number/) | Easy | [`sorting_and_grouping`](sorting_and_grouping/28.sql) | HAVING COUNT = 1, MAX over empty set gives NULL |
| 29 | 1045 | [Customers Who Bought All Products](https://leetcode.com/problems/customers-who-bought-all-products/) | Medium | [`sorting_and_grouping`](sorting_and_grouping/29.sql) | relational division by count |
| 30 | 1731 | [The Number of Employees Which Report to Each Employee](https://leetcode.com/problems/the-number-of-employees-which-report-to-each-employee/) | Easy | [`advanced_select_and_joins`](advanced_select_and_joins/30.sql) | self-join + COUNT/AVG |
| 31 | 1789 | [Primary Department for Each Employee](https://leetcode.com/problems/primary-department-for-each-employee/) | Easy | [`advanced_select_and_joins`](advanced_select_and_joins/31.sql) | flag OR single-department subquery |
| 32 | 610 | [Triangle Judgement](https://leetcode.com/problems/triangle-judgement/) | Easy | [`advanced_select_and_joins`](advanced_select_and_joins/32.sql) | CASE on triangle inequality |
| 33 | 180 | [Consecutive Numbers](https://leetcode.com/problems/consecutive-numbers/) | Medium | [`advanced_select_and_joins`](advanced_select_and_joins/33.sql) | gaps-and-islands (id - ROW_NUMBER) |
| 34 | 1164 | [Product Price at a Given Date](https://leetcode.com/problems/product-price-at-a-given-date/) | Medium | [`advanced_select_and_joins`](advanced_select_and_joins/34.sql) | latest change before date UNION default price |
| 35 | 1204 | [Last Person to Fit in the Bus](https://leetcode.com/problems/last-person-to-fit-in-the-bus/) | Medium | [`advanced_select_and_joins`](advanced_select_and_joins/35.sql) | running SUM window |
| 36 | 1907 | [Count Salary Categories](https://leetcode.com/problems/count-salary-categories/) | Medium | [`advanced_select_and_joins`](advanced_select_and_joins/36.sql) | UNION ALL of conditional counts (keeps zero rows) |
| 37 | 1978 | [Employees Whose Manager Left the Company](https://leetcode.com/problems/employees-whose-manager-left-the-company/) | Easy | [`subqueries`](subqueries/37.sql) | NOT EXISTS |
| 38 | 626 | [Exchange Seats](https://leetcode.com/problems/exchange-seats/) | Medium | [`subqueries`](subqueries/38.sql) | CASE on parity + last odd seat |
| 39 | 1341 | [Movie Rating](https://leetcode.com/problems/movie-rating/) | Medium | [`subqueries`](subqueries/39.sql) | two ranked CTEs + UNION ALL |
| 40 | 1321 | [Restaurant Growth](https://leetcode.com/problems/restaurant-growth/) | Medium | [`subqueries`](subqueries/40.sql) | daily totals + 7-row window |
| 41 | 602 | [Friend Requests II: Who Has the Most Friends](https://leetcode.com/problems/friend-requests-ii-who-has-the-most-friends/) | Medium | [`subqueries`](subqueries/41.sql) | symmetrise edges with UNION, then count |
| 42 | 585 | [Investments in 2016](https://leetcode.com/problems/investments-in-2016/) | Medium | [`subqueries`](subqueries/42.sql) | two COUNT windows (shared tiv_2015, unique location) |
| 43 | 185 | [Department Top Three Salaries](https://leetcode.com/problems/department-top-three-salaries/) | Hard | [`subqueries`](subqueries/43.sql) | DENSE_RANK per department |
| 44 | 1667 | [Fix Names in a Table](https://leetcode.com/problems/fix-names-in-a-table/) | Easy | [`advanced_string_functions`](advanced_string_functions/44.sql) | UPPER/LOWER/SUBSTRING |
| 45 | 1527 | [Patients With a Condition](https://leetcode.com/problems/patients-with-a-condition/) | Easy | [`advanced_string_functions`](advanced_string_functions/45.sql) | LIKE on word prefix |
| 46 | 196 | [Delete Duplicate Emails](https://leetcode.com/problems/delete-duplicate-emails/) | Easy | [`advanced_string_functions`](advanced_string_functions/46.sql) | multi-table DELETE self-join |
| 47 | 176 | [Second Highest Salary](https://leetcode.com/problems/second-highest-salary/) | Medium | [`advanced_string_functions`](advanced_string_functions/47.sql) | scalar subquery with LIMIT/OFFSET (NULL if absent) |
| 48 | 1484 | [Group Sold Products By The Date](https://leetcode.com/problems/group-sold-products-by-the-date/) | Easy | [`advanced_string_functions`](advanced_string_functions/48.sql) | GROUP_CONCAT(DISTINCT ... ORDER BY) |
| 49 | 1327 | [List the Products Ordered in a Period](https://leetcode.com/problems/list-the-products-ordered-in-a-period/) | Easy | [`advanced_string_functions`](advanced_string_functions/49.sql) | filtered aggregate + HAVING |
| 50 | 1517 | [Find Users With Valid E-Mails](https://leetcode.com/problems/find-users-with-valid-e-mails/) | Easy | [`advanced_string_functions`](advanced_string_functions/50.sql) | REGEXP + case-sensitive domain check |

## Notes on the trickier ones
- **180 Consecutive Numbers**: gaps-and-islands; `id - ROW_NUMBER() OVER (PARTITION BY num ORDER BY id)` is constant within a run of equal values.
- **185 Department Top Three Salaries**: `DENSE_RANK`, not `RANK` or `ROW_NUMBER`, so that ties share a place and don't consume one.
- **1321 Restaurant Growth**: aggregate to one row per day first, then a 7-row window; filter out the first 6 days.
- **585 Investments in 2016**: two `COUNT(*) OVER (PARTITION BY ...)` windows replace two correlated subqueries.
- **1164 Product Price at a Given Date**: latest change on or before the date, `UNION` the default price 10 for products with no earlier change.
