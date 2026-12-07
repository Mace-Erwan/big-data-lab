# Lab 9: Trino gold layer - Answers

## Connection

**What does the `catalog=` parameter of `connect()` change in the statements which follow?**

It sets the default catalog. With `catalog="lakehouse"`, I can write `silver.orders` instead of
`lakehouse.silver.orders`. I still wrote the full names in the lab, so it didn't change much for me.

## Catalogs, schemas and tables

**Which Trino type holds `ordered_at`? Does it keep a time zone?**

`timestamp(6) with time zone`. So yes, it keeps the time zone.

**What does Trino report for `order_id`?**

`varchar`, so it's just text, not `uuid`. Trino reads the type that Spark wrote.

## Query the silver layer

**Explain the output of the queries just run.**

I got 2,833 orders and 50 users, like in Spark. The lab says 5,000, but my data is different. AE and FM have the
most users (3 each). In AE (3 users) and AP (2 users), nobody has a city. These are US military addresses, so the
Spark lab couldn't find a city in them. The orphan query gave 0, so every order has a user.

**Which test of the dbt lab does the orphan query replace? What would you write to run it on every refresh?**

The `relationships` test. It checks that every `user_id` in `orders` exists in `users`. I would add it to the
`schema.yml` and run `dbt test` (or `dbt build`) every time the data is refreshed.

**Trino returned the results without a job to submit or a session to create. What does that tell about when to
choose Trino instead of Spark?**

Trino is always running, so it answers right away. It's good for quick questions and dashboards. Spark is better for
big jobs, where a slow start doesn't matter.

## Iceberg metadata

**How many snapshots does `silver.orders` have? Which engine wrote them?**

4 snapshots: one `overwrite` (`1677...`) and 3 `append`. Spark wrote all of them, in the DataFrame and Iceberg labs.
In `$history`, the append `2065...` shows `is_current_ancestor = False`, because I cancelled it.

**List the files of the table with `aws s3 ls`, and compare with the `$files` table. Which one does not need access
to the bucket, and why?**

`aws s3 ls` shows 4 files, but `$files` only shows 3 (3 + 1 + 2,829 rows). The extra file is the order I cancelled.
It's still in the bucket, but it's not part of the table anymore. `$files` doesn't need to look in the bucket. It
reads the table's metadata, which Trino finds through Polaris.

## Gold layer

**Why does `user_activity` use a `LEFT JOIN` while `orders_by_state_month` uses an inner join? Which one depends on
the result of the orphan query?**

`user_activity` starts from the users and must keep all of them, even the ones with no order. So it needs a
`LEFT JOIN`. `orders_by_state_month` starts from the orders, so a normal join is enough. This one depends on the
orphan query: an order with no user would just disappear. I had 0, so nothing was lost.

**`current_date` makes `age` change each day. What does it imply for the refresh of the table?**

The ages are only right on the day the table is built. So the table has to be rebuilt every day.

**Where do the data files of the gold tables live, and who decided their location?**

In my bucket, under `warehouse/gold/`. For example
`s3://user-e-mace-ece/warehouse/gold/top_products-08793307.../data/...parquet`. The main folder comes from Polaris,
and Trino added the table name with a random part at the end. I didn't choose it.

## Refresh a gold table

**How many snapshots does the table have after the refresh, and what is the `operation` of each?**

Each refresh adds 2 snapshots, a `delete` and an `append`. So after one refresh there are 3: `append` (the
creation), `delete`, `append`. I ran the refresh twice by mistake, so I have 5: `append`, `delete`, `append`,
`delete`, `append`. With time travel on the first snapshot I still got 6 products, like now.

**Between the `DELETE` and the `INSERT`, a dashboard reads the table. What does it see? What would change with a
`MERGE`?**

It sees an empty table. With a `MERGE`, everything happens in one step, so the dashboard sees the old data or the
new data, but never an empty table.

## Compare with Spark

**What does each engine need to run the `top_products` query, beyond the query itself?**

Spark needs a session, the Iceberg package, and the S3 and Polaris keys in its settings. Trino only needs a
connection. Everything else is already set up on the Trino server.

**For each of these cases, would you choose Trino or Spark?**

- a dashboard refreshed every minute: Trino, because it answers fast
- a nightly job on 10 TB of bronze files: Spark, because it's made for big jobs and can retry the parts that fail
- a data scientist exploring the silver layer: Trino, because it's quick and only needs SQL

**Trino fails the whole query when a worker is lost. Why is it acceptable for the queries of this lab, and not for a
transformation of 10 TB?**

My queries take a few seconds, so I can just run them again. A 10 TB job can take hours, and losing all of it
because of one worker would waste a lot of time.
