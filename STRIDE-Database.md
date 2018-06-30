## STRIDE
Much of our research is based on the Stanford Clinical Data Warehouse (aka STARR, formerly STRIDE).
Our primary data source within STARR is [Epic "Clarity" database](https://www.med.upenn.edu/dac/epic-clarity-data-warehousing.html), from which STARR has provided us data for all Stanford hospital _inpatients_ from 2008 onward.
For more information about the STARR data warehouse, see [this overview](https://med.stanford.edu/researchit/infrastructure/clinical-data-warehouse.html).

## PostgreSQL
STARR delivers the data to us as compressed `.csv` files.
We have extracted and loaded the data from these files into a [PostgreSQL](https://www.postgresql.org/about/) database.
For our purposes, PostgreSQL is mostly identical to MySQL or vanilla SQL.

If you are not familiar with SQL, please refer to the following resources.
* **Free online SQL courses:** [Codecademy](https://www.codecademy.com/learn/learn-sql), [Khan Academy](https://www.khanacademy.org/computing/computer-programming/sql), and [w3schools](https://www.w3schools.com/sql/default.asp)
* **SQL syntax reference:** [w3schools](https://www.w3schools.com/sql/sql_quickref.asp)
* **psql command-line tool reference:** [PostgreSQL](https://www.postgresql.org/docs/current/static/app-psql.html)

## Accessing the database
Before attempting to access the database, please ensure you have completed the required [data usage training and agreements](https://github.com/HealthRex/CDSS/wiki/Data-usage-training-and-agreements).

Our database contains two types of tables: 
1. source (raw) tables directly from STARR
2. derived (processed) tables aggregated from source tables

### Source Tables
As a convention, source tables are named named `stride_***`. To load these table locally, :
1. Install a local PostgreSQL database server instance.
2. Clone the `CDSS` GitHub repo so you have access to the `medinfo/db` utility directory.
3. Edit the `LocalEnv.py` file to point to a new blank database you created.
4. Follow the [instructions for loading STRIDE tables](https://github.com/HealthRex/CDSS/blob/master/stride/stride.md) either from raw CSVs or psql dump files.

### Derived Tables
The `medinfo/dataconversion` package contains several scripts to pre-process the raw data above into a `cpoeStats.sql` (**C**omputerized **P**rovider **O**rder **E**ntry statistics) schema with "one true code table" (`clinical_item`) that records the overall "vocabulary" of possible events that can happen on a patient timeline (e.g., medication X is ordered, lab result Y returns, diagnosis code Z is assigned). In this way, most patient records can be summarized in a single transaction table of patient-event-timestamp records (`patient_item`), similar to an entity-attribute-value structure. Note that these can both be problematic approaches to general database design, but here facilitates many association studies of clinical data spanning different categories (e.g., meds, diagnoses, outcomes, demographics, etc.).

Follow the [instructions for building these tables locally](https://github.com/HealthRex/CDSS/blob/master/scripts/CDSS/cdss.md).

### Cloud Access
For convenience, we have hosted a copy of the database in the cloud using [Amazon Relational Database Service (RDS)](https://aws.amazon.com/rds/).

To access this database:
1. Obtain the group Amazon credentials from Dr. Chen or Santhosh.
2. In the [RDS dashboard](https://console.aws.amazon.com/rds/home?region=us-east-1#db-snapshots:), highlight the `healthrex-db-snapshot-2018-05-25` instance and restore a snapshot (Actions > "Restore Snapshot").
3. Note the *Endpoint*, *Port*, *Username*, and *DB Name* configuration details.
   (Retrieve default user-password combinations from shared LastPass account)
4. Use Postgres.app (Mac), pgAdmin (Windows), or `psql` (command-line) along with the above configuration details to connect to the RDS instance.
5. After you are done using the RDS instance, return to the RDS instance and select "Terminate" under the "Instance Actions" dropdown (do not create a snapshot unless you made changes you want to retain). We pay ~$1 per hour = $100s per month the database is running, so this is important =)

## How do I query that?
For examples of how to answer specific clinical research questions, see [STRIDE SQL Tutorial](https://github.com/HealthRex/CDSS/wiki/STRIDE-SQL-Tutorial).






