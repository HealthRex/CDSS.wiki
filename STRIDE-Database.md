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

There are two ways to access the data: (a) cloud storage or (b) local storage.

### Cloud
For convenience, we have hosted a copy of the database in the cloud using [Amazon Relational Database Service (RDS)](https://aws.amazon.com/rds/).

To access this database:
1. Obtain the group Amazon credentials from Dr. Chen or Santhosh.
2. In the [RDS dashboard](https://console.aws.amazon.com/rds/home?region=us-east-1#dbinstances:), highlight the `healthrex-db` instance and the "Configuration Details" tab below it.
3. Note the *Endpoint*, *Port*, *Username*, and *DB Name* configuration details.
   (Retrieve default user-password combinations from shared LastPass account)
4. Under the "Instance Actions" dropdown, select "Start" to start the RDS instance (this will take a few minutes; the instance "Status" will change to "available" when complete).
5. Use Postgres.app (Mac), pgAdmin (Windows), or `psql` (command-line) along with the above configuration details to connect to the RDS instance.
6. After you are done using the RDS instance, return to the RDS instance and select "Terminate" under the "Instance Actions" dropdown (do not create a snapshot unless you made changes you want to retain). We pay ~$1 per hour = $100s per month the database is running, so this is important =)

### Local (recommended)
If you have at least 75 GB of free disk storage on your local computer, we recommend that you load the database locally (the database will be faster for you and there's less risk of breaking the cloud database).

To build and access this database:
1. Obtain access to the shared [STRIDE-Inpatient-2008-2014](https://stanfordmedicine.app.box.com/folder/2798256323) (10GB) and [STRIDE-Inpatient-2014-2017](https://stanfordmedicine.box.com/s/7nj3e9hftb0djycqkqaenaoumfryd2vz) (5GB) Box folders from Dr. Chen or Santhosh.
2. Download the folder to your local hard drive.
  (You may need to opt-in to use of Stanford MEDICINE Box first: http://med.stanford.edu/box/opt-in.html)

## Source vs. Derived Tables
Our database contains two types of tables: 
1. source (raw) tables directly from STARR
2. derived (processed) tables aggregated from source tables

### Source Tables
As a convention, source tables are named named `stride_***`. To load these table locally:
1. Install a local PostgreSQL database server instance.
2. Clone the `CDSS` GitHub repo so you have access to the `medinfo/db` utility directory.
3. Edit the `LocalEnv.py` file to point to a new blank database you created.
4. Download shared Box folder "STRIDE-Inpatient-2008-2014".
5. Run `insertData.py` script in Box folder. (This will take a long time. Plan to run at least overnight, if not a couple.)

### Derived Tables
The `medinfo/dataconversion` package contains several scripts to pre-process the raw data above into a `cpoeStats.sql` (**C**omputerized **P**rovider **O**rder **E**ntry statistics) schema with "one true code table" (`clinical_item`) that records the overall "vocabulary" of possible events that can happen on a patient timeline (e.g., medication X is ordered, lab result Y returns, diagnosis code Z is assigned). In this way, most patient records can be summarized in a single transaction table of patient-event-timestamp records (`patient_item`), similar to an entity-attribute-value structure. Note that these can both be problematic approaches to general database design, but here facilitates many association studies of clinical data spanning different categories (e.g., meds, diagnoses, outcomes, demographics, etc.).

This conversion process will take a long time (~days), so usually just done in batch for major data updates. For convenience and speed, previously converted copies of the derived data have been dumped into a Box subfolder. To load these tables:
1. Create a blank test database with the schema definition in `cpoeStats.sql`:
```  
> psql -f medinfo/db/definition/cpoeStats.sql -U <YourDBUsername> testdb
```
2. Create another blank application database, but restore it with sample data:
* Box Data Directory: STRIDE-Inpatient-2008-2014/dump2009-2014-5year-time
* Restore Script Driver: restoreCPOETables.sh
* This can take hours (overnight) to all finish `patient_item` and `clinical_item_association` tables. Make sure you start with a blank database and that the Indexes and Constraints don't yet exist, otherwise it will drag down the insert/population process

## How do I query that?
For examples of how to answer specific clinical research questions, see [STRIDE SQL Tutorial](https://github.com/HealthRex/CDSS/wiki/STRIDE-SQL-Tutorial).


==============================================

* stride_2008_2017
Consolidated deidentified Stanford inpatient data from 2008-2017.
https://stanfordmedicine.box.com/s/rck10343row27p24jsbpjs9ciajbyspc

Directories (for most users, can skip to the final one that has gone through assorted pre-processing)
- raw - Gzipped CSV files provided by STRIDE (Research IT)
   Some manual corrections to clean up formatting errors ->
- clean - Gzipped CSV files after some cleanup of misformatting by CDSS/stride
  Use CDSS/stride/core/StrideLoader.py with script code to get into PostgreSQL database with schema definition
  Use CDSSLoader scripts to run dataconversion modules into abstracted patient_item
- medinfo_2008_2017 - PostgreSQL dumps of the above files for rapid reloading into PostgreSQL instance, as well as derived tables (e.g., patient_item).
  Includes restore_...sql scripts to run restore commands to database instance






