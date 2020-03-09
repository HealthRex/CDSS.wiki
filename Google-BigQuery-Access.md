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

