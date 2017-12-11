# STRIDE
Much of our research is based on the Stanford Clinical Data Warehouse (aka STARR, formerly STRIDE).
Our primary data source within STARR is [Epic "Clarity" database](https://www.med.upenn.edu/dac/epic-clarity-data-warehousing.html), based on Stanford hospital patients from 2008 onward.
For more information about the STARR data warehouse, see [this overview](https://med.stanford.edu/researchit/services/clinical-data-warehouse.html).

# PostgreSQL
STARR delivers the data to us as compressed `.csv` files.
We have extracted and loaded the data from these files into a [PostgreSQL](https://www.postgresql.org/about/) database.
For our purposes, PostgreSQL is mostly identical to MySQL or vanilla SQL.

If you are not familiar with SQL, please refer to the following resources.
* **Free online SQL courses:** [Codecademy](https://www.codecademy.com/learn/learn-sql), [Khan Academy](https://www.khanacademy.org/computing/computer-programming/sql), and [w3schools](https://www.w3schools.com/sql/default.asp)
* **SQL syntax reference:** [w3schools](https://www.w3schools.com/sql/sql_quickref.asp)

# Accessing the database
Before attempting to access the database, please ensure you have completed the required [data usage training and agreements](https://github.com/HealthRex/CDSS/wiki/Data-usage-training-and-agreements).

There are two ways to access the data: (a) cloud storage or (b) local storage.

## Cloud
For convenience, we have hosted a copy of the database in the cloud using [Amazon Relational Database Service (RDS)](https://aws.amazon.com/rds/).

To access this database:
1. Obtain the group Amazon credentials from Dr. Chen or Santhosh.
2. In the [RDS dashboard](https://console.aws.amazon.com/rds/home?region=us-east-1#dbinstances:), highlight the `healthrex-db` instance and the "Configuration Details" tab below it.
3. Note the *Endpoint*, *Port*, *Username*, and *DB Name* configuration details.
4. Under the "Instance Actions" dropdown, select "Start" to start the RDS instance (this will take a few minutes; the instance "Status" will change to "available" when complete).
5. Use Postgres.app (Mac), pgAdmin (Windows), or `psql` (command-line) along with the above configuration details to connect to the RDS instance.
6. After you are done using the RDS instance, return to the RDS instance and select "Stop" under the "Instance Actions" dropdown (do not create a snapshot).

## Local (recommended)


# How do I query that?