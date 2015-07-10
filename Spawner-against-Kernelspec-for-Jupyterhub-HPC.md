Our purpose is for users to be able to:

* access an instance of `Jupyterhub`
* login with CILogon credentials (connected previously to the user's XSEDE account)
* do computing on an HPC computing node
* be able to spawn engines with IPython Parallel

## What are advantages and disadvantages of using a custom Spawner against a KernelSpec?

### Custom Spawner

A `Spawner` is the part of the `Jupyterhub` architecture that takes care of launching the Jupyter notebook processes, for example [`DockerSpawner`](https://github.com/jupyter/dockerspawner) spawns notebooks in a Docker container for each user.

A proof-of-concept implementation is available in `RemoteSpawner`, see http://zonca.github.io/2015/04/jupyterhub-hpc.html. Here the Jupyterhub instance takes care of launching a job via `qsub` on a supercomputer, the job consists of `jupyterhub-singleuser` with proper configuration.
`jupyterhub-singleuser` is a thin wrapper around `Jupyter Notebook`, so the full notebook is running on a single computing node of a cluster with SSH tunneling of the required ports so that the Jupyterhub instance can proxy the notebook to the user's browser.

In this configuration it is easy to run IPython Parallel, it also works within the notebook UI.

**Issues:**

* The user has all notebooks running on a single computing node, so all the notebooks need to fit in memory. On the plus side, the user only pays for 1 node.
* A Spawner is installed system-wide on a Jupyterhub instance, so all users connect to notebooks on the same Supercomputer, it is not possible to have some local and some remote notebooks or connect to different HPC resources. A workaround would be to have a Jupyterhub instance for each HPC system, they could run on the same server, this setup should not be resource intensive.

### KernelSpec

A `KernelSpec` is a feature of Jupyter Notebook, not of Jupyterhub. It is a way of customizing how each kernel is launched.

It is possible to create a `KernelSpec` that launches a kernel remotely, see for example [`remote_ikernel`](https://bitbucket.org/tdaff/remote_ikernel) and then SSH-tunnels the required ports.

KernelSpecs are available in a dropdown menu once the Jupyter Notebook session has started. So in this case the Jupyterhub instance will run the Jupyter notebook locally (we could potentially use `DockerSpawner` here). Then **each notebook** can run either locally or on any remote resource, so we could natively support multiple HPC systems in the same Jupyterhub instance.

It has the advantage that even if the HPC job expires, the Jupyter notebook interface remains responsive. A restart of the kernel could then launch another job on the queue and in any case the user can save the notebook.

**Issues**:

* The Jupyter notebook runs on the Jupyterhub instance, so notebooks are saved there, not on the Supercomputer home folder. A workaround could be to mount the Supercomputer home to the Jupyterhub instance.
* It would be very difficult to support IPython parallel, it would never work on the notebook UI, as that assumes to have direct access to `qsub`. A workaround could be to have instead scripts installed globally on the Supercomputer that the users can run from the notebook to launch IPython parallel jobs.
