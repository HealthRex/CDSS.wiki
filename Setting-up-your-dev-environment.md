    git clone https://github.com/HealthRex/CDSS.git
    CDSS/setup.sh

If the script outputs "Success!" you're ready to go.

## Amazon AWS
Use the lab credentials in LastPass (stanford.healthrex@gmail.com).
On the EC2 dashboard, create a new instance (default to a free tier instance for simple uses).
Create a new SSH keypair if necessary.

    ssh -i path/to/private/ssh/key.pem ec2-user@xxx.xxx.xxx.xxx

After successfully logging in...

    sudo yum install git
    sudo yum install emacs
    mkdir ~/healthrex
    cd ~/healthrex
    git clone https://github.com/HealthRex/CDSS.git
    cd ~/healthrex/CDSS

    sudo -u postgres psql postgres
    postgres=# \password postgres

_Enter password..._

    postgres=# \q

    ./setup.sh


    

