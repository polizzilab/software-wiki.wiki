# Polizzi lab dry lab wiki

Shared softwares are installed on the workstation under  `/nfs/polizzi/shared` and on o2 under  `/n/data1/hms/bcmp/polizzi/lab`. Click the side bar --> to view softwares in each category.

If you install a new piece of software, please:
* Put it on the workstation and/or O2 under the corresponding category.
* Add an entry to the wiki page of that software category (hit "edit" in the upper right)
* Add your name and update the date
* Consider including example scripts or a tutorial for how to use the software.
* Ping the other group members on the `#computation` slack channel

*Did you know!* We have collected helpful tips and tricks for how to effectively work with computers on the [Tips and Tricks](https://github.com/polizzilab/software-wiki/wiki/Tips-and-Tricks) page.

## Compute resources

The lab has the following computer resources:

### Personal computer

* For small/simple tasks

### Lab workstation: `npl1.in.hwlab`

* For medium-sized tasks and development
* [VPN](https://hms.az1.qualtrics.com/jfe/form/SV_dhUZWxTUoclZoJD?Q_JFE=qdg) [access](https://it.hms.harvard.edu/our-services/network-and-servers/vpn) is required to log in to the workstation from outside networks.
* Your home directory is at `/nfs/polizzi/$USER` and your username is (first initial) + (last name).
* You have read access to others' home directories.
* You have read + write access to the shared directory at `/nfs/polizzi/shared`.
* Tasks can be run directly from the command line. Please be conscious this is a shared resource, so make sure to leave computational resources for others to use!
    * If you are running a task on multiple cores, you can specify how many cores to use; e.g. with [GNU parallel](https://www.gnu.org/software/parallel/) you can specify with the `-P` flag: `parallel -P 32 'python pdb2fasta.py {} > fastas_protassign/{/}' ::: /nfs/polizzi/npolizzi/Combs2/database/pdb_protassign_2p5_0p3_c/*`

### [o2 cluster](https://harvardmed.atlassian.net/wiki/spaces/O2/pages/2071724057/Orientation+for+New+O2+Cluster+Users): `o2.hms.harvard.edu`

* For larger-scale or repetetive tasks
* Your home directory is at `/home/$USER` and your username is (first two letters of first name) + (first letter of last name) + (4 numbers).
* You do *not* have read access to your labmates home directories by default!
    * If you want to give your labmates access to your home directory, you can change the group of your home directory to `polizzi` with `chgrp -R polizzi ~`, and then give everyone in the polizzi access to your home dir with `chmod -R g-w ~`.
* You have write and read access to the shared lab resources at `/n/data1/hms/bcmp/polizzi/lab`.
* When you log in, you are taken to a login node; you are not allowed to run compute-intensive jobs on this. Rather, jobs are sent through the [SLURM](https://harvardmed.atlassian.net/wiki/spaces/O2/pages/1586793632/Using+Slurm+Basic) software, which schedules and manages jobs for the hundreds (thousands)? of users of the shared resources.

### GPU workstation
### Future workstations?

