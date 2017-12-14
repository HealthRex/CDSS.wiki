    git clone https://github.com/HealthRex/CDSS.git
    CDSS/setup.sh

If the script outputs "Success!" you're ready to go.

## Amazon EC2
Use the lab credentials in LastPass (stanford[DOT]healthrex[AT]gmail[DOT]com).
On the [EC2 dashboard](https://console.aws.amazon.com/ec2/v2/home), create a new instance (default to a free tier instance for anything simple).

If necessary, create a new SSH keypair and download it locally.
On the [EC2 instance dashboard](https://console.aws.amazon.com/ec2/v2/home?region=us-east-1#Instances:sort=instanceId), select the instance you just created and copy the "Public DNS."
Use the following command to ssh into the EC2 instance.

    ssh -i path/to/private/ssh/key.pem ec2-user@xxx.xxx.xxx.xxx

After successfully logging in, run the following commands:

    sudo yum install git
    sudo yum install emacs
    mkdir ~/healthrex
    cd ~/healthrex
    git clone https://github.com/HealthRex/CDSS.git
    cd ~/healthrex/CDSS

Now run the setup script to download required third-party libraries and initialize the database.

    ./setup.sh

Recommended production database configuration: `Prod PostgreSQL DB Config` in LastPass.
Recommended test database configuration: `Test PostgreSQL DB Config`.

If the production RDS instance is not running, you can initialize
We have a shared RDS instance for querying the EHR database.



***

Historical notes on a more manual setup process if you're trying to pull together or debug certain elements are accessible under [scripts/CDSS/setupNotes.txt](https://github.com/HealthRex/CDSS/blob/master/scripts/CDSS/setupNotes.txt)


