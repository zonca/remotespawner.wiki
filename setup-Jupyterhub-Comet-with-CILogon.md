## (ONETIME setup) Link your XSEDE and your UC single signon

In order to use Jupyter notebooks on Comet computing nodes, you need to have a XSEDE account with computational hours on Comet and an account supported by CILogon.
CILogon supports many UC campuses accounts, unfortunately Google accounts are not supported by Comet.

### Get a certificate identification from CILogon

* Open <https://cilogon.org>
* Select your institution as identity provider
* Login with your credentials

You will be redirected back to this page:

![](http://www.cilogon.org/_/rsrc/1404140775351/xsede/cilogon-xsede-getcert2.png?width=600)

You DO NOT NEED to enter the password or download the certificate.
Just copy the "Certificate Subject" to be used in the next step.

### Configure XSEDE access

The Jupyterhub-Comet science gateway needs to login to Comet with your certificate in order to submit a job, therefore we need to authorize the CILogon certificate on the XSEDE portal.

* Open <https://portal.xsede.org/group/xup/profile>

![](http://www.cilogon.org/_/rsrc/1404142119883/xsede/portal-add-dn.png?width=600)

* Click the "Manage DNs" button on the left
* Paste your CILogon Certificate Subject (that you previously saved in a document for your records) into the text box, then click the "Add DN" button. This will register your CILogon certificate with XSEDE. 

**It may take up to one business day for XSEDE service providers to process your registration**, so try after a few hours or the next day.

## Connect to the Jupyterhub-Comet instance

Now connect to <https://jupyter.calit2.optiputer.net:9090>, login with your CILogon credentials, this should spawn a Jupyter instance on Comet.
You can check if this works by logging in to Comet and typing:

    squeue -u $USER