# Lab 7: Iceberg - Answers

## Inspect the files

**Which files contain the actual rows?**

The Parquet files in the `data/` folder. The main one had my 2,829 orders.

**Which files describe the table?**

The files in the `metadata/` folder: the `.metadata.json` files, the snapshot files and the manifest files.

**Why does an Iceberg table need more than the Parquet files?**

Because the Parquet files only contain data. The metadata says which files are part of the table now, what the
schema is, and what the older versions were. For example, the file of the order I rolled back in the DataFrame lab
was still in `data/`, but it wasn't part of the table anymore.

## Explore Iceberg metadata

**How many snapshots does the table currently have?**

Two: the first write with 2,829 orders, and the append from the DataFrame lab. The second one isn't the current
version anymore because I rolled it back.

**How many data files belong to the current table?**

Only one, the file with the 2,829 orders.

**What information does the `snapshots` table contain that the Parquet files do not?**

When each version was created, what kind of operation it was (overwrite or append), and how many rows were added.
Parquet files don't keep this history.

## Create a second snapshot

**How many snapshots are there now?**

Three. After adding 3 orders, the table had 2,832 orders.

**Did the original Parquet files disappear?**

No, the original file was still there and unchanged. Iceberg just added a small new file with the new orders and
some new metadata files.

**Why does Iceberg create a new snapshot instead of simply replacing the table?**

So the old version is not lost. I can still read it or go back to it, and someone reading the table during the write
doesn't see half-written data.

## Time travel

**What does time travel read?**

An older version of the table. With the first snapshot, I got 2,829 orders instead of 2,832.

**Why can Iceberg access an older version without making a complete copy of the table?**

Because the old snapshot still points to the old files, which were never deleted. The new version reuses the same
files and just adds new ones.

**What would happen if the old snapshot's metadata and data files were physically deleted?**

I couldn't go back to that version anymore. The current table would still work.

## Schema evolution

**Did the existing Parquet files have to be rewritten?**

No. Adding the `source` column only created a new metadata file. The old rows just have `NULL` in the new column:
I got 2,832 rows with `NULL` and 1 with `spark`.

**Where is the new schema recorded?**

In the table metadata, in the new `metadata.json` file.

**Why is schema evolution a table-level operation rather than simply changing a Parquet file?**

Because the table is made of many Parquet files. Iceberg keeps one schema for the whole table, so old and new files
are read the same way without rewriting them.

## Compare Iceberg with Parquet

**Which one is simply a collection of Parquet files?**

`silver/spark/orders.parquet/`. It only has a data file and a `_SUCCESS` file.

**Which one has table metadata and snapshots?**

`warehouse/silver/orders/`, which has a `metadata/` folder.

**How would you safely replace a Parquet directory while another query is reading it?**

I would write the new data in another folder first, then switch to it when it's finished. If I overwrite the folder
directly, a query reading it at the same time could fail or see wrong data.

**How does Iceberg make the table state visible atomically?**

Iceberg writes the new files first, then switches to the new metadata file in one step. So readers see either the
old version or the new one, never something in between.

**Why is a catalog needed once several engines need to share the same Iceberg table?**

So all the engines (Spark, Trino...) find the same tables and agree on which version is the current one. My `hadoop`
catalog is just files in the bucket, which is fine for one Spark session but not safe when several tools write at
the same time.

## Exercises

**1. Create `lab.silver.users` as an Iceberg table**

The table already existed from the DataFrame lab, with 50 users.

**2. Append a new batch of users and inspect the snapshots**

I appended 2 users. The table then had 2 snapshots: the first write and the append.

**3. Time travel before and after the append**

With the first snapshot, I got 50 users. With the current version, I got 52.

**4. Add a `country` column**

I added a `country` column and inserted one user with `US`. I got 52 users with `NULL` and 1 with `US`. Then I rolled
the table back to the first snapshot (50 users), because the next labs use this table.

**5. Compare the S3 layout of the users and orders tables**

Both tables look the same in S3: a `data/` folder and a `metadata/` folder. `orders` had more files because I changed
it more times.

**6. Explain the difference between Parquet, Iceberg, and an Iceberg catalog**

Parquet is a file format that stores data in columns. Iceberg is a table format: it groups Parquet files into a
table with a schema and a history of versions. A catalog keeps the list of tables and their current version, so
different tools can use them.

## Note

I didn't run the cleanup command, because the Polaris and Trino labs use these tables.
