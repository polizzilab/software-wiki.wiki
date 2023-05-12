## On the o2 cluster

The cluster has miniconda available. To set it up, run `module load miniconda3` and then `conda init bash`. This sets up a snippet in your .bashrc to automatically activate the conda base environment whenever you log in to the workstation (or run a job?). Restart your shell for these changes to take effect.

It is advisable to use [mamba](https://mamba.readthedocs.io/en/latest/installation.html) to manage your packages as it is faster and less fussy.