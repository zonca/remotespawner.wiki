## (ONETIME setup) Link your XSEDE and your UC single signon accounts

Follow <http://www.cilogon.org/xsede#TOC-XSEDE-User-Portal>,
just the first section, before the part about Globus.

You should now be able to login to the XSEDE portal with your UC account credentials.

## Configure SSH passwordless from Comet to the Jupyterhub instance

On comet:

    cp /oasis/scratch/comet/zonca/temp_project/tunnelbot_rsa ~/.ssh
    chmod 600 ~/.ssh/tunnelbot_rsa

with this SSH private key you can setup tunnelling between Comet and the Jupyterhub instance,
but you cannot actually login to the Jupyterhub instance

## Configure the Python environment on Comet

* install Anaconda Python 3 64 bit in your home on Comet
* let the installer modify `.bashrc` to add Anaconda to your path
* install the `jupyterhub-singleuser` script:

        cd ~/anaconda*/bin
        wget https://gist.githubusercontent.com/zonca/6639369d2e588b78cd4a/raw/9b41816f7e4f6dddbb8411ba02c2727de533c5ba/jupyterhub-singleuser
        chmod u+x jupyterhub-singleuser

* create a `notebooks` folder on comet to hold your notebooks

## Connect to the Jupyterhub-Comet instance

Now connect with the browser to port 9090 on the instance, login with your CILogon credentials, this should spawn a Jupyter instance on Comet.
You can check if this works by logging in to Comet and typing:

    qstat -u yourusername