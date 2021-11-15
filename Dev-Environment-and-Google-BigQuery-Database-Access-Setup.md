Primary tech stack includes
- Python (scipy, pandas, scikit-learn, matplotlib)
- R for certain statistical analyses (e.g., propensity score matching)
- Google BigQuery database (mostly replacing local PostgreSQL 9.6 instances)
- HTML/JavaScript for web applications
- Git(Hub) for source control, issue+project tracking, Wiki notes

For regular work, I like having a local copy of databases and code setup to facilitate mobile development and collaboration. Some of this is becoming out of date however, as we're migrating from (local) PostgreSQL database copies to a hosted Google BigQuery database service. If you just want to get a quick start on a Linux server running with much of the infrastructure setup, walkthrough this workshop/tutorial:
- [DevWorkshop Notes](https://github.com/HealthRex/CDSS/blob/master/scripts/DevWorkshop/ReadMe.AWSDevEnvironment.txt) 
  Step-by-step instructions for getting an Amazon Web Services compute and database instance off the ground.
  This is worth going through either way, as it includes general notes on getting a development environment running.

If you want to get a local setup on your laptop, download and install
- Python 3.6+
- Git

See (https://github.com/HealthRex/CDSS/blob/master/setup/setup.sh) for examples on getting additional Python library dependencies installed.

See (https://github.com/HealthRex/CDSS/wiki/STARR-STRIDE-Deidentified-Database) for notes on the Stanford STRIDE deidentified inpatient database many of us our commonly using, and how to get a local version up.

Basic dev skills recommended
- SQL queries (mostly to pull things out of databases)  
  https://www.w3schools.com/sql/default.asp  
  https://technically.dev/posts/sql-for-the-rest-of-us.html
  https://brohrer.github.io/sql_resources.html  
  https://cloud.google.com/bigquery/docs/how-to  
- Unix command-line use (digital notebooks and interactive parsers good for playing around, but eventually you'll need to produce and execute reusable code modules. Respectively, being able to SSH connect and remote control a server).
  https://practicalunix.org/
- Git or other Version Control system
  Standard software engineering practice. Commit and Push any code changes to repository by end of any day code is edited. Don't wait for a server meltdown, hard drive failure, or stolen laptop to learn this lesson the hard way.
  Git has more complex (branching and pull request) functionality than is necessary in most cases.
  At the least, learn how to git clone, add, commit, push, pull and merge conflicts with other users.
- Python programming (including object-oriented programming and automated unit testing)  
  https://wiki.python.org/moin/BeginnersGuide  
  https://brohrer.github.io/python_resources.html  
  https://pandas.pydata.org/pandas-docs/stable/getting_started/comparison/comparison_with_r.html
- R tidyverse, dplyr data manipulation, regression / glmnet models  
  https://rstudio.com/wp-content/uploads/2015/02/data-wrangling-cheatsheet.pdf
- The [Computational Social Science Course](https://5harad.com/mse231/) has a nice introductory lab workshop that reviews many basic data manipulation concepts in [R-dplyr, Unix command line, Python streaming](https://drive.google.com/open?id=0B01s8toiGe4NQVgwcFprTlU3UkE)
- Review the [DevWorkshop](https://github.com/HealthRex/CDSS/tree/master/scripts/DevWorkshop) code directory for various tutorials on core tools and skills, such as practicing SQL queries, unit testing, PivotTables, and more.
- Medical Statistics Review  
  https://lagunita.stanford.edu/courses/Medicine/MedStats./Summer2015/about

Windows dev environment notes
- Example profile script to setup command-line environment variables for Windows dev environment
  https://github.com/HealthRex/CDSS/blob/master/setup/windows.profile.bat



# Google BigQuery Database Access

## DevWorkshop
See workshop tutorial notes for guidance
- https://github.com/HealthRex/CDSS/blob/master/scripts/DevWorkshop/ReadMe.GoogleCloud-BigQuery-VPC.txt

Another workshop tutorial on practicing clinical data SQL queries 
- https://github.com/HealthRex/CDSS/blob/master/scripts/DevWorkshop/ReadMe.SQLQuery.txt

## Access Control 
Multiple tiers of access security
- Publicly available Google Cloud Platform / BigQuery that anyone can be granted access to
- Access restricted to those with Stanford.edu account (still not secure enough for PHI / High-Risk data)
- Access restricted to those connected Stanford VPN with respective access controls
  (The last is supported by Nero / Stanford Research Computing Center and is deemed acceptable for high-risk = protected health information, whereas the former are not)

### Non-PHI / Non-High Risk Data
Google Cloud Platform mining-clinical-decisions is a Stanford.edu restricted project for the group
- Project administrator needs to grant project or BigQuery access to GCP project
  - https://console.cloud.google.com/iam-admin/iam?authuser=3&project=mining-clinical-decisions

### PHI / High Risk Data
Google Cloud Platform som-nero-phi-jonc101 is a Stanford Nero-PHI compliant restricted project for the group
- User needs to download install and run VPN client Full Traffic non-split-tunnel (requires two factor authentication)
  - https://uit.stanford.edu/service/vpn
- Project administrator needs to add Stanford user to workgroup for Nero-PHI compliant access
  - https://workgroup.stanford.edu/main/WGApp
  - If extra privileges still needed, will need to contact SRCC sys admins to grant.

# API and Script / Programmatic Access

## Authenticating
source: https://cloud.google.com/bigquery/docs/authentication/

Google Cloud SDK (requires Python)
https://cloud.google.com/sdk/install
- Install then run 

    gcloud init

Need to create authentication key JSON file

    gcloud auth application-default login

Should require a web login, then creates local JSON file that can use to simulate login via stanford.edu account to a specific project. (The key appears tied to one user login and one GCP project.)

### 2. Set an environment variable so your code knows where to find this key file.
* **Mac/Linux:** export GOOGLE_APPLICATION_CREDENTIALS="[PathToKeyFile]"
* **Windows(cmd):** set GOOGLE_APPLICATION_CREDENTIALS=[PathToKeyFile]
(Or Python scripts in medinfo code tree will likely import LocalEnv.py that can set it)

Big Query Python API reference: https://googleapis.github.io/google-cloud-python/latest/index.html

Install Python modules for connection

    pip install --upgrade google-cloud-bigquery

