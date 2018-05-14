TO DO - TO DO - TO DO - Expand out this documentation section to help people get setup under different environments (Linux, Mac OS, Windows), expectations (local vs. remote vs. no database), and purposes (web server or not).

....................

If you're setting up a local environment on Mac OS or an Amazon Linux server, the below may automate a lot, but process and documentation steps still need work.

    git clone https://github.com/HealthRex/CDSS.git
    CDSS/setup/setup.sh

See the contents of the setup script to figure out the steps it was trying to do for you. Otherwise, review notes on a more manual setup process if you're trying to pull together or debug certain elements

[scripts/CDSS/setupNotes.txt](https://github.com/HealthRex/CDSS/blob/master/scripts/CDSS/setupNotes.txt)

[DevWorkshop Notes](https://github.com/HealthRex/CDSS/blob/master/scripts/DevWorkshop/ReadMe.AWSDevEnvironment.txt) provides related step-by-step instructions for getting an Amazon Web Services compute and database instance off the ground.

## Amazon EC2
If you end up wanting to use some cloud (AWS) servers to do computation work for you, you'll need to setup some login credentials. This may not be necessary if you're able to get most work done on your local development environment.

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

