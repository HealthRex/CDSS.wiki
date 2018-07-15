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



=========================================
Convenience option: Restore an Amazon EC2 Instance that already has a database locally installed.
- Look for AMI (Amazon Machine Image) (e.g., medinfo-STRIDE-inpatient-2008-2014-postgresql or medinfo-stride-inpatient-2008-2017-postgresql)
- Restore the image to a server with the specs (CPU, RAM) that you want.
- Login to the server as ec2-user as per prior instructions (using public key authentication)
- `git pull` the CDSS local code directory to make sure up-to-date
- `sudo service postgresql96 start` to make sure the local PostgreSQL server is running (should be automatically done in .bash_profile starter script)
- Test with `psql postgres` to see if able to connect to the local database
- CDSS/LocalEnv.py should already be edited to point to the local database server, so CDSS/medinfo/db/DBUtil.py usage should naturally point there.
- Try running unit test suite (TestCDSS.py) to verify things working appropriately. If errors with certain dependency libraries/packages missing, then install them via yum (e.g., `sudo yum install XXX`) or pip (e.g., `pip install XXX`).
- If need to connect to local database as postgres superuser, authentication is by local Unix account. Super user act as postgres to the default database instance.
`sudo -u postgres psql`

- Syncing database across server (e.g., RDS to EC2 or local to RDS or RDS to local, etc.)
`pg_dump -h localhost -U localuser dbname | psql -h remotehost -U remoteuser dbname`
Better to run in background, and "nohup" so you can logout and have it still running. But may be be difficult if need to respond to password prompt. Can export/set an environment variable for the database password `export PGPASSWORD=XXX` to preempt the password prompt, and then add background control options:
`nohup pg_dump -h localhost -U localuser dbname | psql -h remotehost -U remoteuser dbname &> log.sync.log &`
For example:
`nohup pg_dump -h stride-inpatient-2008-2017-forsynctoec2.cwyfvxgvic6c.us-east-1.rds.amazonaws
.com -U postgres stride_inpatient_2008_2017 | psql stride-inpatient-2008-2017 &> log.sync.log &`