# Interview Preparation

## Technical questions

### 1. Explain a LEFT JOIN.
A LEFT JOIN returns every row from the left table, plus matching rows from the right table. Where there is no match, the right table's columns are NULL. For example, joining `customers` to `orders` keeps customers who have never ordered, and filtering for `orders.order_id IS NULL` lists them. I also check row counts after a join, because several matches on the right will duplicate left rows and can inflate totals.

### 2. How do you handle missing data?
First I measure how much is missing and in which columns, then ask why. A blank discount may mean "no discount", while a blank sale amount may be a capture error. Depending on the cause, I fill with a known value, impute (for example, the median by category), keep it as "Unknown", or drop the rows. I record the choice and check whether it changes the conclusion.

### 3. Mean versus median?
The mean is the sum divided by the count. The median is the middle value of the sorted data. The mean is pulled by extreme values, so for skewed data such as transaction amounts, the median better describes a typical case. A large gap between them is a sign to look at the distribution.

### 4. What does a p-value mean?
It is the probability of getting a result at least as extreme as the one observed, assuming the null hypothesis is true. A small p-value means the data would be unusual if there were no real effect. It is not the probability that the null hypothesis is true, and it says nothing about how large or important the effect is.

### 5. How would you investigate a sudden drop in sales?
1. Confirm it is real: check for missing days, duplicates or a changed definition.
2. Size it: compare with the previous period and the same period last year.
3. Break it down by branch, product, channel and customer group.
4. Split revenue into number of orders and average order value.
5. Test likely causes such as stock-outs, price changes, promotions or holidays.
6. Report what the evidence supports, what is still uncertain, and a next action.

## Behavioural questions (STAR)

### Tell me about a time you delivered as part of a team under a deadline.
- **Situation:** In my programme, our team had a five-day sprint (the Northstar Sprint) to build a customer support deflection MVP for a fictional retail company.
- **Task:** My developer tasks included the sample data and the logic behind the order, support and stock lookups. I was also responsible for go-live readiness documentation.
- **Action:** I created sample JSON data files, wrote `script.js` with asynchronous fetch functions for the three lookups, contributed to the Returns and Refunds flow specification, co-wrote the MVP limitations section and prepared an audit trail workbook.
- **Result:** A live prototype was deployed with four working support journeys.

### Tell me about a time you solved a problem with data.
- **Situation:** In my capstone, Duka Electronics (a synthetic retailer with 8 branches in Kenya) had 23 months of sales records and a promotion budget to plan.
- **Task:** Recommend where to spend it to grow profitable revenue.
- **Action:** I cleaned 26,811 order lines in pandas, removing 525 duplicates and flagging returns. I queried the data in SQL, compared revenue with margin by category, and segmented customers by recency, frequency and monetary value (RFM).
- **Result:** Accessories earned 18% of gross profit from 7% of revenue, and 230 high-value customers had stopped buying. I recommended accessory bundles and a win-back campaign instead of blanket discounts. A 20% win-back scenario adds about KES 3.5M revenue a year. This is an estimate, not a measured result.

## Capstone follow-up questions

**What is RFM?** It scores each customer on how recently they bought (recency), how often (frequency) and how much they spent (monetary), then groups similar scores. Champions are high on all three.

**How did you clean the data?** I audited it first, then removed exact duplicates, standardised branch names and date formats, dropped rows with missing or impossible quantities, and flagged returns and guest customers. Each step was logged.

**Why did Mombasa dip?** I don't know. The drop in March and April 2026 was statistically clear, but I had no stock data to confirm a cause.

**What are the limitations?** The data is synthetic, the analysis is observational so it cannot prove cause, there is only one December, and the win-back figure is a scenario.

**Tell me about an experiment you analysed.** In my PesaPap assignment, a simplified sign-up screen converted 13.8% of users against 10.5% for the original (chi-square p = 0.0052, 95% CI for the lift +1.0 to +5.7 points). I recommended rolling it out, while checking that users were randomly assigned because the groups were slightly uneven.
