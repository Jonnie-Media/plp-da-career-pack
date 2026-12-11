# Interview Preparation

## Part A: Technical questions

### 1. Explain a LEFT JOIN
A LEFT JOIN returns every row from the left table and the matching rows from the right table. Where there is no match, the right-hand columns are NULL. I use it when I must keep all records from the main table, for example all registered users and their transactions, including users who never transacted.

```sql
SELECT u.user_id, COUNT(t.txn_id) AS txn_count
FROM users u
LEFT JOIN transactions t ON t.user_id = u.user_id
GROUP BY u.user_id;
```
An INNER JOIN would drop users with no transactions and overstate average activity. A common trap: filtering the right table in `WHERE` turns the LEFT JOIN into an inner join, so put that condition in the `ON` clause.

### 2. How do you handle missing data?
First I find out why it is missing: random, systematic (for example a field only collected after an app update) or a data-entry error. Then I choose:
- **Quantify first:** percentage missing per column and per segment.
- **Drop** rows or columns when the share is small and the gaps look random, or the column is unusable.
- **Impute** with the median for skewed numeric data, the mode for categories, or group-wise values (for example the county median), and add a "was missing" flag if missingness itself may be informative.
- **Leave as NULL** when it carries meaning, such as "no second transaction".
- **Document** every decision so results are reproducible and stakeholders know the limits.

### 3. Mean versus median
The mean is the arithmetic average and is pulled by outliers. The median is the middle value and is robust to them. For skewed data such as incomes, transaction amounts or rainfall in a drought year, the median describes a typical case better. If the mean is well above the median, the data is right-skewed. I report both, plus the spread, when the difference matters.

### 4. What does a p-value mean?
The p-value is the probability of seeing a result at least as extreme as the one observed, assuming the null hypothesis (no real effect) is true. A small p-value (commonly below 0.05) means the data is unlikely under "no effect", so we reject the null. It is **not** the probability that the null is true, and it does not measure effect size or business importance. I always pair it with the effect size and a confidence interval, and I check that the sample is large enough.

### 5. How would you investigate a sudden drop in sales?
1. **Confirm it is real:** check for data issues such as a broken pipeline, a tracking change or missing days.
2. **Size and time it:** when did it start, and is it a sudden step or a gradual slide? Compare with the same period last week and last year to rule out seasonality.
3. **Segment it:** break down by product, region, channel, customer type and device to find where the drop is concentrated.
4. **Split the metric:** sales = traffic × conversion × average order value. Which part fell?
5. **Look for causes:** price changes, stock-outs, promotions ending, outages, competitor moves, payment failures, holidays.
6. **Recommend:** report the finding with evidence, propose a fix and set up monitoring or an alert.

---

## Part B: Behavioural questions (STAR)

> Numbers below are sample data. Replace them with your real results before submitting.

### Story 1: Tell me about a time you solved a problem with data
- **Situation:** During my PLP capstone (Track A), the dataset had 14% missing values and inconsistent date formats in the signup_date column, which made my first summary numbers unreliable.
- **Task:** I had to produce an analysis a stakeholder could trust before Demo Day.
- **Action:** I profiled missingness by column, wrote a reusable cleaning script (`src/cleaning.py`) with documented rules, validated row counts before and after, and recorded my assumptions in the data README.
- **Result:** The cleaned data let me deliver 4 insights, including that repeat buyers within 14 days were 3.2x more likely to stay active, and the repository was reproducible end to end.

### Story 2: Tell me about a time you worked in a team or handled a challenge
- **Situation:** In a group of five for a Database Management Systems assignment at Kirinyaga University, we had one deadline and uneven progress across the questions.
- **Task:** I needed to make sure my part was done and that the final submission was consistent.
- **Action:** I proposed splitting the questions by strength, agreed a shared checklist and an earlier internal deadline, and reviewed the SQL and normalisation work of teammates for consistency.
- **Result:** We submitted on time with all four questions complete, and our group scored 18/20 and the lecturer praised the clear 3NF design.
