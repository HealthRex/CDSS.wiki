# Purpose
One of the main challenges in working with a clinical database is translating a clinical research question into the SQL query/queries necessary to address it. Doing so requires you to build familiarity with clinical nomenclature, SQL syntax, database schema, data collection limitations, etc.

This tutorial is *not* meant to provide a comprehensive overview of any of those things. Instead, it simply walks through a sequence of increasingly complex questions to demonstrate techniques for figuring out how to answer them.

In particular, this tutorial will focus on the following:
1. How do I figure out what's even *in* the database?
2. How do I answer questions about change over time? 
3. How do I compare across patient populations?
4. How do I connect physician decisions to patient conditions?
5. 

# Questions

For each of the answers below, anything with the prefix `psql=>` is a `psql` [meta-command](https://www.postgresql.org/docs/current/static/app-psql.html).

## What tables exist in the database?

`psql=> \d`

This command will list all tables in the database.

## What's the schema for table `stride_patient`?

`psql=> \d stride_patient`

This command will list the column name, column type, and any indices/constraints on the table.

## How many unique patients are there in the database?

`SELECT COUNT(DISTINCT pat_id) FROM stride_patient;`

Note the use of the `DISTINCT` qualifier in this command, which ensures we don't double-count if the same `pat_id` is listed in two separate records within this table.

## How many patients were admitted 

## How often do patients 

## How do I export data from a query?

`\COPY (SELECT COUNT(DISTINCT pat_id) FROM stride_patient) TO '/local/path/to/destination/file.csv' WITH CSV`

Replace `SELECT...stride_patient` with the query of interest to export any data to local CSV.
