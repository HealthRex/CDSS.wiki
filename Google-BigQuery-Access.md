# Admin



# API and Script / Programmatic Access

## Authenticating
source: https://cloud.google.com/bigquery/docs/authentication/

### 1. Download a json key:
1. In the GCP Console, go to the Create service account key page.
    [GO TO THE CREATE SERVICE ACCOUNT KEY PAGE](https://console.cloud.google.com/apis/credentials/serviceaccountkey)
2. From the Service account list, select New service account.
3. In the Service account name field, enter a name.
4. From the Role list, select Project > Owner.
    Note: The Role field authorizes your service account to access resources. You can view and change this field later by using the GCP Console. If you are developing a production app, specify more granular permissions than Project > Owner. For more information, see granting roles to service accounts.
5. Click Create. A JSON file that contains your key downloads to your computer.

### 2. Set the environment variable.
* **Mac/Linux:** export GOOGLE_APPLICATION_CREDENTIALS="[PATH]"
* **Windows(cmd):** set GOOGLE_APPLICATION_CREDENTIALS=[PATH]

To be continued... 

Big Query Python API reference: https://googleapis.github.io/google-cloud-python/latest/index.html

Install Python modules for connection

    pip install --upgrade google-cloud-bigquery