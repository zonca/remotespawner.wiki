## (ONETIME setup) Link your XSEDE and your UC single signon accounts

Follow <http://www.cilogon.org/xsede#TOC-XSEDE-User-Portal>,
just the first section, before the part about Globus.

You should now be able to login to the XSEDE portal with your UC account credentials.

## Get the certificate

This will **not** be necessary once authentication is in place. The certificate expires after a few hours, so you will need to repeat this again.

Connect to the instance with the Jupyterhub running in "local mode" and load this notebook by drag-n-drop the .ipynb to your Jupyter dashboard:

https://gist.github.com/zonca/af9fde9719ef5dc031e0

At cell 14, you have to click on that link, login with UCSD single signon, and then wait 1 minute for the redirect to fail, then paste the redirection URL to the cell below.

This will create a certificate `usercreds` in your home folder on the Jupyterhub instance.
If everything is setup correctly you should be able to ssh passwordless from the Jupyterhub instance to Comet running:

    export X509_USER_PROXY=`pwd`/usercreds
    gsissh comet.sdsc.edu

**Important**: I assumed everywhere that the username is the same on the Jupyterhub instance and on Comet...

## Configure SSH passwordless from Comet to the Jupyterhub instance

On comet:

    ssh-copy-id jupyterhubinstancehostname.edu 

Please ssh at least once to verify SSH signature.

## Configure the Python environment on Comet

* install Anaconda Python 3 64 bit in your home on Comet
* let the installer modify `.bashrc` to add Anaconda to your path
* install the `jupyterhub-singleuser` script:

        cd ~/anaconda*/bin
        wget https://gist.githubusercontent.com/zonca/6639369d2e588b78cd4a/raw/9b41816f7e4f6dddbb8411ba02c2727de533c5ba/jupyterhub-singleuser
        chmod u+x jupyterhub-singleuser

* create a `notebooks` folder on comet to hold your notebooks

## Connect to the Jupyterhub-Comet instance

Now connect with the browser to port 9000 on the instance, login with your ssh user credentials (not Comet), this should spawn a Jupyter instance on Comet.
You can check if this works by logging in to Comet and typing:

    qstat -u yourusername