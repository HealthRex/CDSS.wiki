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
- Project administrator may need to grant project or BigQuery access to GCP project
  - https://console.cloud.google.com/iam-admin/iam?authuser=3&som-nero-phi-jonc101
  


# API and Script / Programmatic Access

## Authenticating
source: https://cloud.google.com/bigquery/docs/authentication/

### 1. Download a json key:
1. In the GCP Console, go to the Create service account key page.
    [GO TO THE CREATE SERVICE ACCOUNT KEY PAGE](https://console.cloud.google.com/apis/credentials/serviceaccountkey)
2. From the Service account list, select New service account.
3. In the Service account name field, enter a name (e.g., jonc101api).
4. From the Role list, select permissions needed (e.g., BigQuery > Viewer).
    Note: The Role field authorizes your service account to access resources. You can view and change this field later by using the GCP Console. If you are developing a production app, specify more granular permissions than Project > Owner. For more information, see granting roles to service accounts.
5. Click Create. A JSON file that contains your key downloads to your computer. Don't lose this file!

### 2. Set an environment variable so your code knows where to find this key file.
* **Mac/Linux:** export GOOGLE_APPLICATION_CREDENTIALS="[PathToKeyFile]"
* **Windows(cmd):** set GOOGLE_APPLICATION_CREDENTIALS=[PathToKeyFile]

To be continued... 

Big Query Python API reference: https://googleapis.github.io/google-cloud-python/latest/index.html

Install Python modules for connection

    pip install --upgrade google-cloud-bigquery
