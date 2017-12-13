## Purpose
One of the main challenges in working with a clinical database is translating a clinical research question into the structured data query/queries necessary to address it. Doing so requires you to build familiarity with clinical nomenclature, SQL syntax, database schema, data collection limitations, etc.

This tutorial is *not* meant to provide a comprehensive overview of any of those things. Instead, it simply walks through a sequence of increasingly complex questions to demonstrate techniques for figuring out how to answer them.

In particular, this tutorial will focus on the following:
1. How do I figure out what's even *in* the database?
2. How do I answer questions about change over time? 
3. How do I compare across patient populations?
4. How do I connect patient conditions to physician decisions?
5. How do I connect physician decisions to patient outcomes?

## Tutorial

1. [What tables exist in the database?](https://github.com/HealthRex/CDSS/wiki/STRIDE-SQL-Tutorial#what-tables-exist-in-the-database)
2. [What's the schema for the table `stride_patient`?](https://github.com/HealthRex/CDSS/wiki/STRIDE-SQL-Tutorial#whats-the-schema-for-the-table-stride_patient)
3. [How many unique patients are there in the database?](https://github.com/HealthRex/CDSS/wiki/STRIDE-SQL-Tutorial#how-many-unique-patients-are-there-in-the-database)
4. [What is the patient demographic breakdown?](https://github.com/HealthRex/CDSS/wiki/STRIDE-SQL-Tutorial#what-is-the-patient-demographic-breakdown)
5. [What were the 10 most common admission diagnoses in 2012?](https://github.com/HealthRex/CDSS/wiki/STRIDE-SQL-Tutorial#what-were-the-10-most-common-admission-diagnoses-in-2012)
6. [How have patient demographics changed over time?](https://github.com/HealthRex/CDSS/wiki/STRIDE-SQL-Tutorial#how-have-patient-demographics-changed-over-time)
7. [What percentage of patients who are admitted to the hospital for a heart attack pass away?](https://github.com/HealthRex/CDSS/wiki/STRIDE-SQL-Tutorial#what-percentage-of-patients-who-are-admitted-to-the-hospital-for-a-heart-attack-pass-away)
8. [How do I export data from a query?](https://github.com/HealthRex/CDSS/wiki/STRIDE-SQL-Tutorial#how-do-i-export-data-from-a-query)

### What tables exist in the database?

**Query**
```
psql=> \d
```

**Output**
```
                                     List of relations
 Schema |                              Name                               |   Type   |  Owner  
--------+-----------------------------------------------------------------+----------+---------
 public | backup_link_patient_item                                        | table    | jonc101
 public | backup_link_patient_item_backup_link_patient_item_id_seq        | sequence | jonc101
 public | clinical_item                                                   | table    | jonc101
 public | clinical_item_association                                       | table    | jonc101
 public | clinical_item_association_clinical_item_association_id_seq      | sequence | jonc101
 public | clinical_item_category                                          | table    | jonc101
 public | clinical_item_category_clinical_item_category_id_seq            | sequence | jonc101
 public | clinical_item_clinical_item_id_seq                              | sequence | jonc101
 public | clinical_item_link                                              | table    | jonc101
 public | clinical_item_link_clinical_item_link_id_seq                    | sequence | jonc101
:
```

**Notes**

In addition to executing SQL commands, `psql` can execute a number of [meta-commands](https://www.postgresql.org/docs/current/static/app-psql.html), the most important of which are `\d` (**d**escribe the database) and `\q' (**q**uit the `psql` shell).

For the rest of this tutorial, queries with the prefix `psql=>` are actually meta-commands executed via the `psql` shell. A trailing `:` in the output indicates there are more lines (we'll only show the first 10).

### What's the schema for the table `stride_patient`?

**Query**
```
psql=> \d stride_patient
```

**Output**
```
  Table "public.stride_patient"
   Column   |  Type   | Modifiers 
------------+---------+-----------
 pat_id     | text    | 
 death_date | date    | 
 birth_year | integer | 
 gender     | text    | 
 race       | text    | 
 ethnicity  | text    | 
```

**Notes**

Appending the name of a table to the `\d` meta-command lists its column names, column types, and any indices/constraints on the table. The `Modifiers` column lists constraints on the column values (e.g. that a certain value cannot be NULL).

### How many unique patients are there in the database?

**Query**
```
SELECT 
    COUNT(DISTINCT pat_id) 
FROM 
    stride_patient;
```

**Output**
```
 count 
-------
 74880
```

**Notes**

SQL commands must be terminated with a `;` – otherwise they won't execute when you hit ENTER.

The `DISTINCT` qualifier ensures we don't double-count if the same `pat_id` is listed in two separate records within this table.

### What is the patient demographic breakdown?
**Query**
```
SELECT 
    SUM(CASE WHEN gender = 'MALE' THEN 1 ELSE 0 END) AS males,
    SUM(CASE WHEN gender = 'FEMALE' THEN 1 ELSE 0 END) AS females,
    SUM(CASE WHEN race LIKE '%ASIAN%' THEN 1 ELSE 0 END) AS asians,
    SUM(CASE WHEN race LIKE '% HISPANIC%' THEN 1 ELSE 0 END) AS hispanics,
    SUM(CASE WHEN race LIKE '%BLACK%' THEN 1 ELSE 0 END) AS blacks,    
    SUM(CASE WHEN race LIKE '%PACIFIC ISLANDER%' THEN 1 ELSE 0 END) AS pacific_islanders,
    SUM(CASE WHEN race LIKE '%WHITE%' THEN 1 ELSE 0 END) AS whites,
    SUM(CASE WHEN race LIKE '%OTHER%' THEN 1 ELSE 0 END) AS race_other,
    SUM(CASE WHEN race LIKE '%UNKNOWN%' THEN 1 ELSE 0 END) AS race_unknown
FROM
    stride_patient;
```

**Output**
```
 males | females | asians | hispanics | blacks | pacific_islanders | whites | race_other | race_unknown 
-------+---------+--------+-----------+--------+-------------------+--------+------------+--------------
 36479 |   38396 |   8568 |       328 |   3225 |               929 |  47176 |      13552 |         1699
```

**Notes**

The `SUM(CASE...END)` idiom is extremely helpful for succinctly transforming tables. In particular, it is useful for taking a single variable (`gender`) and transforming it into multiple variables (`males` and `females`).

Note the difference in the string comparison for `gender` vs. `race`. There are only two possible values in the database for `gender`, but there are multiple possible values for `race` which might be of interest in identifying Asians. In particular, the regular expression '%ASIAN%' captures each of the following possible values: `ASIAN, HISPANIC`, `ASIAN, NON-HISPANIC`, `ASIAN`, and `ASIAN - HISTORICAL CONV`.

Also, note that there's an explicit value in the database for individuals whose race is `UNKNOWN`, a simple demonstration of the limitations in patient data collection.

### What were the 10 most common admission diagnoses in 2012?
Query:
```
SELECT
    ci.name AS icd9_code,
    ci.description AS description,
    COUNT(DISTINCT pi.patient_item_id) AS num_patients
FROM
    patient_item as pi
JOIN
    clinical_item AS ci
ON
    pi.clinical_item_id = ci.clinical_item_id
WHERE
    EXTRACT(YEAR FROM pi.item_date) = 2012 AND
    ci.clinical_item_category_id = 2 --ADMIT_DX
GROUP BY
    icd9_code,
    description
ORDER BY
    num_patients DESC
LIMIT
    10;
```

**Output**
```
  icd9_code  |                              description                              | num_patients 
-------------+-----------------------------------------------------------------------+--------------
 ICD9.780    | General symptoms                                                      |         1801
 ICD9.786    | Symptoms involving respiratory system and other chest symptoms        |         1603
 ICD9.715    | Osteoarthrosis and allied disorders                                   |         1200
 ICD9.789    | Other symptoms involving abdomen and pelvis                           |          971
 ICD9.789.0  | Abdominal pain                                                        |          861
 ICD9.786.0  | Dyspnea and respiratory abnormalities                                 |          856
 ICD9.996    | Complications peculiar to certain specified procedures                |          708
 ICD9.786.05 | Shortness of breath                                                   |          692
 ICD9.V58    | Encounter for other and unspecified procedures and aftercare          |          669
 ICD9.715.3  | Osteoarthrosis, localized, not specified whether primary or secondary |          667
```

**Notes**

No single table in the database has all the information needed to answer this query. Therefore, we must use a `JOIN` to combine data from multiple sources. The two main tables in this query are `clinical_item`, which contains a list of possible events that could happen in the clinic, and `patient_item`, which contains the list of clinical events that occurred with specific patients.

To ensure we're only counting admit diagnoses, we must filter for `clinical_item_category = 2`. Because `2` is an arbitrary number, we've left a comment indicating that `2` is the `clinical_item_category_id` for `ADMIT_DX`.

To get the top 10 admit diagnoses, we ask `psql` to `ORDER BY num_patients DESC` and only return the top 10 rows.


### How have patient demographics changed over time?
**Query**
```
SELECT 
    admit_year,
    COUNT(DISTINCT patient_id) AS num_patients,
    SUM(male) AS num_males,
    SUM(female) AS num_females,
    SUM(asian) AS num_asian,
    SUM(black) AS num_black,
    SUM(pacific_islander) AS num_pacific_islander,
    SUM(white) AS num_white,
    SUM(other) AS num_other,
    SUM(unknown) AS num_unknown,
    SUM(CASE WHEN admit_year - birth_year > 5 AND admit_year - birth_year <= 17 THEN 1 ELSE 0 END) AS num_5_17,
    SUM(CASE WHEN admit_year - birth_year > 17 AND admit_year - birth_year <= 24 THEN 1 ELSE 0 END) AS num_18_24,
    SUM(CASE WHEN admit_year - birth_year > 24 AND admit_year - birth_year <= 34 THEN 1 ELSE 0 END) AS num_25_34,
    SUM(CASE WHEN admit_year - birth_year > 34 AND admit_year - birth_year <= 54 THEN 1 ELSE 0 END) AS num_35_54,
    SUM(CASE WHEN admit_year - birth_year > 54 AND admit_year - birth_year <= 64 THEN 1 ELSE 0 END) AS num_55_64,
    SUM(CASE WHEN admit_year - birth_year > 64 AND admit_year - birth_year <= 80 THEN 1 ELSE 0 END) AS num_65_80,
    SUM(CASE WHEN admit_year - birth_year > 80 THEN 1 ELSE 0 END) AS num_gt_80
FROM
    (
    SELECT
        p.pat_id AS patient_id,
        CAST(EXTRACT(YEAR FROM dl.noted_date) AS INT) AS admit_year,
        CASE WHEN p.gender = 'MALE' THEN 1 ELSE 0 END AS male,
        CASE WHEN p.gender = 'FEMALE' THEN 1 ELSE 0 END AS female,
        CASE WHEN p.race LIKE '%ASIAN%' THEN 1 ELSE 0 END AS asian,
        CASE WHEN p.race LIKE '%BLACK%' THEN 1 ELSE 0 END AS black,
        CASE WHEN p.race LIKE '%PACIFIC ISLANDER%' THEN 1 ELSE 0 END AS pacific_islander,
        CASE WHEN p.race LIKE '%WHITE%' THEN 1 ELSE 0 END AS white,
        CASE WHEN p.race LIKE '%OTHER%' THEN 1 ELSE 0 END AS other,
        CASE WHEN p.race LIKE '%UNKNOWN%' THEN 1 ELSE 0 END AS unknown,
        p.birth_year AS birth_year
    FROM
        stride_dx_list AS dl
    JOIN
        stride_patient AS p
    ON
        dl.pat_id = p.pat_id
    WHERE
        data_source = 'ADMIT_DX'
) patient_diagnoses
GROUP BY
    admit_year
ORDER BY
    admit_year;
```

**Output**
```
 admit_year | num_patients | num_males | num_females | num_asian | num_black | num_pacific_islander | num_white | num_other | num_unknown | num_5_17 | num_18_24 | num_25_34 | num_35_54 | num_55_64 | num_65_80 | num_gt_80 
------------+--------------+-----------+-------------+-----------+-----------+----------------------+-----------+-----------+-------------+----------+-----------+-----------+-----------+-----------+-----------+-----------
       2009 |         6855 |      4128 |        4312 |      1006 |       435 |                  107 |      5351 |      1422 |         174 |       22 |       410 |       734 |      2423 |      1780 |      2025 |      1045
       2010 |        18208 |     11925 |       12490 |      2804 |      1327 |                  397 |     15710 |      4223 |         177 |       85 |      1192 |      1971 |      6860 |      4939 |      6185 |      3183
       2011 |        18805 |     12186 |       12941 |      2824 |      1329 |                  378 |     16082 |      4512 |         205 |       90 |      1198 |      1993 |      6618 |      5255 |      6729 |      3245
       2012 |        19033 |     12523 |       12703 |      3055 |      1255 |                  336 |     15685 |      4800 |         255 |       75 |      1180 |      2095 |      6503 |      5232 |      6956 |      3186
       2013 |        19245 |     12764 |       12683 |      3034 |      1305 |                  375 |     15206 |      5317 |         365 |       69 |      1129 |      2076 |      6680 |      5241 |      7166 |      3087
       2014 |          978 |       454 |         551 |       121 |        33 |                   12 |       634 |       197 |           9 |        3 |        36 |        74 |       268 |       202 |       317 |       105
```

**Notes**

The original table we were querying (`stride_patient`) only contains demographic information about the patient, without any information about their care. To answer our question, we must combine data from `stride_patient` with `stride_dx_list` using a `JOIN`. The resulting intermediate table (`patient_diagnoses`) contains both demographic and `admit_year` data.

The next level of the query does simple aggregations like previous queries, though note the additional complexity in translating the continuous variable `birth_year` into a discrete age bracket.

This simple change over time analysis illustrates that we probably don't have all the data for 2009 and 2014.

### What percentage of patients who are admitted to the hospital for a heart attack pass away?

**Query**
```
SELECT 
    SUM(CASE WHEN ami_codes > 0 AND death_codes = 0 THEN 1 ELSE 0 END) AS survivals, 
    SUM(CASE WHEN ami_codes > 0 AND death_codes > 0 THEN 1 ELSE 0 END) AS mortalities 
FROM 
    (
    SELECT 
        patient_id, 
        SUM(CASE WHEN description LIKE '%myocardial infarction%' THEN 1 ELSE 0 END) AS ami_codes, 
        SUM(CASE WHEN description LIKE '%Death%' THEN 1 ELSE 0 END) AS death_codes 
    FROM 
        patient_item AS pi 
    JOIN 
        (
        SELECT 
            clinical_item_id, 
            description 
        FROM 
            clinical_item 
        WHERE 
            (name LIKE '%410.9%' AND clinical_item_category_id = 2) OR 
            (name LIKE '%Death')
        ) AS cis 
    ON 
        pi.clinical_item_id = cis.clinical_item_id 
    GROUP BY 
        pi.patient_id
    ) AS patient_items;
```

**Output**
```
 survivals | mortalities 
-----------+-------------
       103 |          25
```

**Notes**

We join `clinical_item` and `patient_item` based on `clinical_item_id` and look for patients who experienced at least one event of "admission with acute myocardial infarction" and either 0 or 1 death dates.

The query includes a few magic numbers, including 410.9 (the ICD9 code for acute myocardial infarction) and 2 (the admit diagnosis `clinical_item_category_id`).

Note that this query will slightly overestimate the mortality rate, because patients who pass away months after their heart attack for unrelated reasons will still be counted as "mortalities" in this query.

### How do I export data from a query?

`\COPY (SELECT COUNT(DISTINCT pat_id) FROM stride_patient) TO '/local/path/to/destination/file.csv' WITH CSV`

Replace `SELECT...stride_patient` with the query of interest to export any data to local CSV. Note the absence of a trailing semicolon.
