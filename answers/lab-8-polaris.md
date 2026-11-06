# Lab 8: Polaris - Answers

## SparkSession with the Polaris catalog

**Which component answered each of the two `SHOW NAMESPACES` commands? How can you tell?**

For `lab`, Spark answered by itself. It just looked at the folders in my bucket and found `silver`. For `polaris`, the
answer came from the Polaris server. I could tell because the result was empty. The `silver` folder was in the
bucket, but Polaris didn't know about it yet.

**Where is the credential used: in the Spark session, in the bucket, or in a request to Polaris?**

In a request to Polaris. Spark sends the `dev` credential to Polaris to log in. The bucket doesn't see it. Spark
reads the files with my own S3 keys.

## Register the Silver table in Polaris

**What did `register_table` write, in Polaris and in the bucket?**

Nothing in the bucket. The `orders` folder had 19 files before and 19 after. Polaris only saved a link to the
current metadata file, `v6.metadata.json`. Then `polaris.silver.orders` gave me 2,833 orders, like
`lab.silver.orders` (my table has 2,833 rows, not 5,000).

**Why is it dangerous to keep writing to this table through the `lab` catalog once it is registered in `polaris`?**

Because each catalog has its own link to the table. If I wrote through `lab`, it would create a `v7.metadata.json`,
but Polaris would still use `v6`. So the two catalogs would show different data.

## Create tables as `dev`

**Where did Polaris store the files for `silver.users`, and why?**

In `warehouse/silver/users/`. My catalog's main folder is `s3://user-e-mace-ece/warehouse/`, and Polaris just adds
the namespace and the table name. It's the same folder as the old `lab.silver.users` table, but the files are new.
The metadata file is called `00000-....metadata.json`, and there's no `version-hint.text`. Before creating it, I
removed the `country` column from my copy, because my old table still had it from the Iceberg lab. The new table
had 50 users.

**What is the difference between "registered" and "created through Polaris" for the data files?**

For `orders`, the files were already there. Polaris just points to them. For `users`, Polaris chose where to put
the table, and new files were written.

## Schema change as `dev`

**Which metadata file records the change? Is it the same file that `register_table` pointed to?**

A new file, `00001-....metadata.json`. It's not the file `register_table` pointed to (that was
`orders/metadata/v6.metadata.json`). The `00000` file didn't change either. Iceberg always writes a new file.

**Which privilege does Polaris check for this statement?**

The right to change the table's structure. When `analyst` tried the same thing, the error said
`not authorized for op ADD_TABLE_SCHEMA`. `dev` can do it because of `CATALOG_MANAGE_CONTENT`.

## Read as the analyst

**Which privilege is missing for the `INSERT`? Which privileges does `catalog_reader` provide?**

`TABLE_WRITE_DATA`, the right to write data. The error said `not authorized for op ADD_TABLE_SNAPSHOT`.
`catalog_reader` only gives read rights: `TABLE_READ_DATA`, `TABLE_READ_PROPERTIES` and `CATALOG_READ_PROPERTIES`.
Reading was fine. `SHOW TABLES` and the count by product worked.

**Did the failed `INSERT` create a snapshot?**

No. As `dev`, I still saw the same 4 snapshots, the last one from November 4, and still 2,833 rows. The `orders`
folder still had 19 files. Spark had started writing a file, but it deleted it when Polaris said no.

## Exercises

**1. Remove the `country` column**

After `DROP COLUMN country`, the column was gone, but the table still had only one snapshot (`6990...`). In S3, I
only got one new metadata file (`00002-....metadata.json`). No new data file. It's a metadata change because only
the list of columns changed, not the data.

**2. A `silver_reader` role**

I created a role called `silver_reader` that can only list and read tables in `silver`. I gave it to a new user,
`reader`, through a new role `silver_analyst`. As `dev`, I created a `gold` namespace with one table,
`orders_by_product`. Then, as `reader`:

- listing `silver` and counting `silver.orders` (2,833) worked
- listing `gold` failed with `not authorized for op LIST_TABLES`
- reading `gold.orders_by_product` failed with `not authorized for op LOAD_TABLE`

## Note

At the end, as `dev`, I deleted `silver.users`, `gold.orders_by_product` and the `gold` namespace. I kept
`silver.orders` because the Trino lab needs it.
