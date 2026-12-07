# Lab 10: Trino star schema - Answers

## Questions

**Are these checks sufficient to guarantee that every order is correctly represented in `fact_orders`?**

No. They only check totals and missing links. An order could be linked to the wrong user or the wrong day, and the
totals would still be right. For example, if two users got swapped, nothing would change in the counts. I would add
more checks: compare the totals by product and by user with silver, make sure no key appears twice in a dimension,
make sure `date_key` is the same day as `ordered_at`, and make sure the `order_id` list is the same as in silver.

**What is the grain of `fact_orders`? Of `dim_date`?**

`fact_orders`: one row per order. `dim_date`: one row per day.

**Which assertion fails if `silver.users` contains the same `user_id` twice? Which one fails if an order has no
product (`NULL`)?**

If a `user_id` is there twice, `dim_user` gets 2 rows for that user and their orders get counted twice. So the first
check fails (`silver_orders == fact_orders`), and the one on units too. If an order has no product, it stays in the
table but with an empty `product_key`, so the `unmatched == 0` check fails.

**The surrogate keys are generated with `row_number()`. What happens to `user_key` if `dim_user` is rebuilt after a
new user is added? What does it imply for `fact_orders`?**

The numbers can change. They follow the order of `user_id`, so a new user can push the others down by one. Then
`fact_orders` would point to the wrong users, unless I rebuild it too.

**`dim_user` overwrites the attributes of a user. If a user moves to another state, which state do the past orders
show? What would a dimension that keeps the history of the changes need?**

The old orders would show the new state, because each user has only one row. To keep the history, I would need one
row for each version of the user, with a start date, an end date and a way to know which one is the current one.

**Compare `orders_by_state_month` and the star query which rebuilds it. Which questions does each one answer without
a new table, and what does the star cost at query time?**

`orders_by_state_month` answers one question only, orders by state and month, but it's fast because the result is
already there. The star can answer lots of questions (by product, by day of the week, by age...) without a new table.
The cost is that every query has to do the joins and the counts again.

## Exercises

**1. Partitioned table**

I made `orders_by_state_month_part`, split by month. The normal table has 1 file with 50 rows. The new one has 4
files, one per month, in folders like `month_month=2020-02`, with 17, 10, 13 and 10 rows. With a filter on February,
`EXPLAIN ANALYZE` showed that the normal table read 50 rows and threw away 80% of them. The split table only read
10 rows. Trino only opened the February file.

**2. Cohorts**

`gold.cohorts` has 11 decades of birth, from 1910 to 2020. In total there are 50 users and 2,833 orders, so nothing
is missing. The average number of units per order is almost the same for every decade, between 2.79 (1980s) and
3.19 (1910s).

**3. Append and `MERGE`**

I added one order to `silver.orders` with Trino (NM, January 2020, 2 cookies, `source = 'trino'`). Silver went from
2,833 to 2,834 orders. The `MERGE` changed only 1 row in `orders_by_state_month`, NM in January, and made one new
snapshot called `overwrite`. With `FOR VERSION AS OF` on the old snapshot I got 2,833 orders, and 2,834 now. I only
refreshed this table, so the other gold tables are now a bit out of date.

**4. `optimize`**

Nothing changed. Before and after, `top_products` had the same 5 snapshots and the same file (6 rows, 760 bytes).
`optimize` puts small files together into bigger ones, but there was only one file, so there was nothing to do.

**5. Same aggregation with Spark**

First I had to start a new VS Code service with the Spark 4.1.1 image. The default image now has Spark 4.3, and the
Iceberg package for Spark 4.1 doesn't work with it. Then Spark, connected to Polaris as `dev`, gave 50 rows and 2,834
orders, like Trino. Spark could also read the gold table that Trino made: 50 rows and 2,834 orders. But
`lab.silver.orders` still gave 2,833, because the old `hadoop` catalog still uses `v6.metadata.json` and doesn't see
the order added by Trino.
