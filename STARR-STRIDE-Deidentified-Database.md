
![](https://github.com/HealthRex/CDSS/blob/master/scripts/LabTestAnalysis/images/sb_pipeline.png)

## STRIDE (Inpatient)
Much of our research is based on the Stanford Clinical Data Warehouse (aka STARR, formerly STRIDE).
Our primary data source within STARR is [Epic "Clarity" database](https://www.med.upenn.edu/dac/epic-clarity-data-warehousing.html), from which STARR has provided us data for all Stanford affiliated patients from 2008 onward.
For more information about the STARR data warehouse, see [this overview](https://med.stanford.edu/researchit/infrastructure/clinical-data-warehouse.html).
You can look online for a [data dictionary](https://med.stanford.edu/content/dam/sm/researchit/Content/STARR-Data-Dictionary.pdf), though ultimately a lot requires just browsing through the data tables and reconstructing what everything means.

In 2019, we now have access to a version of the database that includes both inpatient and outpatient cases (essentially the "STARR Tahoe Datalake), accessible via a Google BigQuery interface (functionally it looks like querying a SQL database). [Data Dictionary](https://docs.google.com/spreadsheets/d/1nX5hxg4nHEYn6mFH7FbMLTahpe_nAGsrhVjXjMchVQc/edit?usp=sharing)


If you are not familiar with SQL, please refer to the following resources.
* **Free online SQL courses:** [Codecademy](https://www.codecademy.com/learn/learn-sql), [Khan Academy](https://www.khanacademy.org/computing/computer-programming/sql), and [w3schools](https://www.w3schools.com/sql/default.asp)
* **SQL syntax reference:** [w3schools](https://www.w3schools.com/sql/sql_quickref.asp)

## Accessing the database
Before attempting to access the database, please ensure you have completed the required [data usage training and agreements](https://github.com/HealthRex/CDSS/wiki/Data-usage-training-and-agreements).

Refer to [Google BigQuery Access Control](https://github.com/HealthRex/CDSS/wiki/Google-BigQuery-Access) for more specific information.


## Data "gotchas"

As with any data set, STRIDE can be misleading. In particular, modeling the complexities of inpatient hospital operations to a set of SQL tables inevitably results in information loss. As a result, simple questions may have surprising (i.e. likely incorrect) answers simply by virtue of quirks in the data collection process.

That being said, we still need to do research. Therefore, our approach is simply to try to understand the limitations in our data set. Here is a (non-exhaustive) list of known limitations.
* _Incomplete data at time boundaries_: While we describe the database as covering the years "2008 – ", we know that coverage is incomplete at the boundaries. For example, we have data for some patients in 2008 but not all, likely because Epic was rolled out slowly to the various departments in the hospital, so there is a period during which only a fraction of patient encounters yielded EMR data. 
* _Inconsistent mortality rates_: The mortality rate declines precipitously from ~2000 per year to ~1400 between 2011 and 2012 (without a corresponding drop in admissions). We suspect that this is caused by changes in how deaths are reported. In particular, the hospital cannot track deaths occurring soon after discharge, and instead relies on the Social Security Death Index (SSDI) to retroactively update its records. We suspect that a change in the SSDI's recording practices/efficacy affected STRIDE's records downstream.
* _Shifting diagnosis frequency_: The top 10 admit and problem list diagnoses shift over the years. While in theory it's possible that these shifts are explained by changes in the patient population, we believe it's more likely the result of changes in medical coding patterns (though it's very difficult to disentangle the two). In particular, diagnoses shift from less specific diagnoses (e.g. general symptoms, abdominal pain, chest symptoms) to more specific ones (e.g. shortness of breath, dyspnea, fever). In addition, after 2014 there is a spike in admissions for chemotherapy and immunotherapy. Similarly, kidney failure starts to dominate problem lists after 2014. We believe part of this change in coding patterns may be driven by the shift from ICD9 to ICD10 codes.
* _Inconsistent proc_id:proc_code mapping_: `order_proc` models all procedures ordered at the hospital. Each unique procedure type is defined by a `proc_id:proc_code` pair. However, this mapping changes in 2014 (e.g. `proc_code` LABA1C maps to `proc_id` 472505 in 2010 and 1036 in 2016). 

## How do I query that?
For examples of how to answer specific clinical research questions, see the [SQL Dev Workshop](https://github.com/HealthRex/CDSS/blob/master/scripts/DevWorkshop/ReadMe.SQLQuery.txt) for directed examples on learning how to query for information out of the database.






