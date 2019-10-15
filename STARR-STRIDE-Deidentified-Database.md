
![](https://github.com/HealthRex/CDSS/blob/master/scripts/LabTestAnalysis/images/sb_pipeline.png)

## STRIDE (Inpatient)
Much of our research is based on the Stanford Clinical Data Warehouse (aka STARR, formerly STRIDE).
Our primary data source within STARR is [Epic "Clarity" database](https://www.med.upenn.edu/dac/epic-clarity-data-warehousing.html), from which STARR has provided us data for all Stanford hospital _inpatients_ from 2008 onward.
For more information about the STARR data warehouse, see [this overview](https://med.stanford.edu/researchit/infrastructure/clinical-data-warehouse.html).
You can look online for a [data dictionary](https://med.stanford.edu/content/dam/sm/researchit/Content/STARR-Data-Dictionary.pdf), though ultimately a lot requires just browsing through the data tables and reconstructing what everything means.

In 2019, we now have access to a version of the database that includes both inpatient and outpatient cases (essentially the "STARR Tahoe Datalake), accessible via a Google BigQuery interface (functionally it looks like querying a SQL database). [Data Dictionary](https://docs.google.com/spreadsheets/d/1nX5hxg4nHEYn6mFH7FbMLTahpe_nAGsrhVjXjMchVQc/edit?usp=sharing)

## Google BigQuery or PostgreSQL
STARR delivers the data to us as compressed `.csv` files, which we are starting to load more into a central Google BigQuery database hosting environment vs. previously installing and setting up local PostgreSQL database servers.

If you are not familiar with SQL, please refer to the following resources.
* **Free online SQL courses:** [Codecademy](https://www.codecademy.com/learn/learn-sql), [Khan Academy](https://www.khanacademy.org/computing/computer-programming/sql), and [w3schools](https://www.w3schools.com/sql/default.asp)
* **SQL syntax reference:** [w3schools](https://www.w3schools.com/sql/sql_quickref.asp)
* **psql command-line tool reference:** [PostgreSQL](https://www.postgresql.org/docs/current/static/app-psql.html)

## Accessing the database
Before attempting to access the database, please ensure you have completed the required [data usage training and agreements](https://github.com/HealthRex/CDSS/wiki/Data-usage-training-and-agreements).

Refer to [Google BigQuery Access Control](https://github.com/HealthRex/CDSS/wiki/Google-BigQuery-Access) for more specific information.

Our database contains two types of tables: 
1. source (raw) tables directly from STARR
2. derived (processed) tables aggregated from source tables

### Source Tables (STRIDE)
As a convention, source tables are named named `stride_***`. To load these table locally, :
1. Install a local PostgreSQL database server instance.
2. Clone the `CDSS` GitHub repo so you have access to the `medinfo/db` utility directory.
3. Edit the `LocalEnv.py` file to point to a new blank database you created.
4. Follow the [instructions for loading STRIDE tables](https://github.com/HealthRex/CDSS/blob/master/stride/stride.md) either from raw CSVs or psql dump files.

### Derived Tables (clinical_item, patient_item, CPOE)
The `medinfo/dataconversion` package contains several scripts to pre-process the raw data above into a `cpoeStats.sql` (**C**omputerized **P**rovider **O**rder **E**ntry statistics) schema with "one true code table" (`clinical_item`) that records the overall "vocabulary" of possible events that can happen on a patient timeline (e.g., medication X is ordered, lab result Y returns, diagnosis code Z is assigned). In this way, most patient records can be summarized in a single transaction table of patient-event-timestamp records (`patient_item`), similar to an entity-attribute-value structure. Note that these can both be problematic approaches to general database design, but here facilitates many association studies of clinical data spanning different categories (e.g., meds, diagnoses, outcomes, demographics, etc.).

Generally, you will not need to do this conversion process yourself. It is very time intensive and will cause consistency problems if everyone does it separate. Typically it will be done once by a team member and the results dumped so that others can quickly just restore/copy the results. For those needing to run the conversion directly, follow the notes in the [database reconstruction directory](https://github.com/HealthRex/CDSS/tree/master/stride).

### AWS (Amazon Web Services) Cloud Access
(((Much of the below information is becoming obsolete as of 2019, as we're migrating towards using Google BigQuery as a central database host environment)))
For convenience, we will host copies of the database in the cloud using [Amazon Relational Database Service (RDS)](https://aws.amazon.com/rds/) or preloaded into an EC2 (Linux Server) instance.

To access this database:
1. Obtain the group Amazon credentials from Dr. Chen.
2. In the [RDS dashboard](https://console.aws.amazon.com/rds/home?region=us-east-1#db-snapshots:), highlight the the database instance of instance and restore a snapshot (Actions > "Restore Snapshot").
(`healthrex-db-snapshot-2018-05-25` has previously curated STRIDE inpatient data from 2008-2014. `stride-inpatient-2008-2017-assoc2016` has STRIDE inpatient data from 2008-2017, with AssociationAnalysis run on the 2016 data.)
3. Note the *Endpoint*, *Port*, *Username*, and *DB Name* configuration details.
   (Retrieve default user-password combinations from shared LastPass account)
4. Use Postgres.app (Mac), pgAdmin (Windows), or `psql` (command-line) along with the above configuration details to connect to the RDS instance.
5. After you are done using the RDS instance, return to the RDS instance and select "Terminate" under the "Instance Actions" dropdown (do not create a snapshot unless you made changes you want to retain). We pay ~$1 per hour = $100s per month the database is running, so this is important =)

Alternatively, if you want to do computing that interfaces with the database on the Amazon EC2 (Linux) servers, then you're probably better off restoring an EC2 instance that already has a copy of the respective database pre-loaded into a PostgreSQL server running right on the EC2 server.
See the starter notes/tutorial: [DevWorkshop - Amazon Web Services](https://github.com/HealthRex/CDSS/blob/master/scripts/DevWorkshop/ReadMe.AWSDevEnvironment.txt)

### Additional Random Tips
- If need to connect to local EC2 database as postgres superuser, authentication is by local Unix account. 
Make the super user act as postgres to connect the default database instance: `sudo -u postgres psql`

- Syncing database across server (e.g., RDS to EC2 or local to RDS or RDS to local, etc.)

`pg_dump -h localhost -U localuser dbname | psql -h remotehost -U remoteuser dbname`

Better to run in background, and "nohup" so you can logout and have it still running. But may be difficult if need to respond to password prompt. Can export/set an environment variable for the database password `export PGPASSWORD=XXX` to preempt the password prompt, and then add background control options:

`nohup pg_dump -h localhost -U localuser dbname | psql -h remotehost -U remoteuser dbname &> log.sync.log &`

For example:

`nohup pg_dump -h stride-inpatient-2008-2017-forsynctoec2.cwyfvxgvic6c.us-east-1.rds.amazonaws
.com -U postgres stride_inpatient_2008_2017 | psql stride-inpatient-2008-2017 &> log.sync.log &`


## Data "gotchas"

As with any data set, STRIDE can be misleading. In particular, modeling the complexities of inpatient hospital operations to a set of SQL tables inevitably results in information loss. As a result, simple questions may have surprising (i.e. likely incorrect) answers simply by virtue of quirks in the data collection process.

That being said, we still need to do research. Therefore, our approach is simply to try to understand the limitations in our data set. Here is a (non-exhaustive) list of known limitations.
* _Incomplete data at time boundaries_: While we describe the database as covering the years "2008 – 2017", we know that coverage is incomplete at the boundaries. For example, we have data for some patients in 2008 but not all, likely because Epic was rolled out slowly to the various departments in the hospital, so there is a period during which only a fraction of patient encounters yielded EMR data. Similarly, we received the data in two batches: 2008–2014 and 2014–2017. We aren't sure whether there was any information lost at the boundaries in 2014. Moreover, some tables only cover certain years (e.g. `stride_admit` has full coverage for 2014–2016, and incomplete coverage for 2013 and 2017).
* _Inconsistent mortality rates_: The mortality rate declines precipitously from ~2000 per year to ~1400 between 2011 and 2012 (without a corresponding drop in admissions). We suspect that this is caused by changes in how deaths are reported. In particular, the hospital cannot track deaths occurring soon after discharge, and instead relies on the Social Security Death Index (SSDI) to retroactively update its records. We suspect that a change in the SSDI's recording practices/efficacy affected STRIDE's records downstream.
* _Shifting diagnosis frequency_: The top 10 admit and problem list diagnoses shift over the years. While in theory it's possible that these shifts are explained by changes in the patient population, we believe it's more likely the result of changes in medical coding patterns (though it's very difficult to disentangle the two). In particular, diagnoses shift from less specific diagnoses (e.g. general symptoms, abdominal pain, chest symptoms) to more specific ones (e.g. shortness of breath, dyspnea, fever). In addition, after 2014 there is a spike in admissions for chemotherapy and immunotherapy. Similarly, kidney failure starts to dominate problem lists after 2014. We believe part of this change in coding patterns may be driven by the shift from ICD9 to ICD10 codes.
* _Inconsistent proc_id:proc_code mapping_: `stride_order_proc` models all procedures ordered at the hospital. Each unique procedure type is defined by a `proc_id:proc_code` pair. However, this mapping changes in 2014 (e.g. `proc_code` LABA1C maps to `proc_id` 472505 in 2010 and 1036 in 2016). We model these two pairs as a single `clinical_item`.

## How do I query that?
For examples of how to answer specific clinical research questions, see the [SQL Dev Workshop](https://github.com/HealthRex/CDSS/blob/master/scripts/DevWorkshop/ReadMe.SQLQuery.txt) for directed examples on learning how to query for information out of the database.






