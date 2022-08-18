# Using the IDAES examples with JupyterHub

:warning: This functionality is currently **unsupported** and subject to change without notice :warning: 

## Using Binder configuration

IDAES does not (yet) have a documented procedure to install the IDAES examples on a custom JupyterHub instance. However, Binder (mybinder.org) is essentially JupyterHub, so it should be possible to look at the Binder configuration in this repository to get an idea of the (minimal) extra steps needed to install and run IDAES.

At the time of writing (2022-08-18):

- The Binder configuration for this repository can be found on the [workshop/ampc](https://github.com/IDAES/examples-pse/tree/workshop/ampc) branch, in the [.binder](https://github.com/IDAES/examples-pse/tree/workshop/ampc/.binder) subdirectory
- For a reference on how Binder uses its configuration files, see https://mybinder.readthedocs.io/en/latest/using/config_files.html