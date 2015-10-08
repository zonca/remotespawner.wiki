## (ONETIME setup) Link your XSEDE and your UC single signon accounts

Follow <http://www.cilogon.org/xsede#TOC-XSEDE-User-Portal>,
just the first section, before the part about Globus.

You should now be able to login to the XSEDE portal with your UC account credentials.

## Connect to the Jupyterhub-Comet instance

Now connect with the browser to port 9090 on the instance, login with your CILogon credentials, this should spawn a Jupyter instance on Comet.
You can check if this works by logging in to Comet and typing:

    squeue -u $USER