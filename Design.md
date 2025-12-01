## LASErMPNN

### Installation Details
workstation installation path: `/nfs/polizzi/bfry/programs/LASErMPNN`

github: https://github.com/polizzilab/LASErMPNN

pulled and maintained by: `bfry`

last date pulled: 12/01/2025

### Usage and Example Scripts

## NISE


## Combs2

### Installation Details

workstation installation path: `/nfs/polizzi/shared/programs/design/Combs2/`  
o2 installation path: `/n/data1/hms/bcmp/polizzi/lab/Combs2/`

github: https://github.com/npolizzi/Combs2 (Note: the most up-to-date branch is called `combs2prop`)

pulled and maintained by: `jchang`, `jmou`, `npolizzi`

last date pulled: 08/05/23

### Usage and Example Scripts

* A general overview of the algorithm can be found [in this google doc](https://docs.google.com/document/d/1ENXd5WWtutNKBLvAVEaefkTEDhXzNpebwMV6FI-SC4I/edit#)
* Brief tutorials on how to run combs can be found [in the repo under tutorials/](https://github.com/npolizzi/Combs2/tree/combs2prop/tutorials):
    * A brief explanation of the steps are in [this notebook](https://github.com/npolizzi/Combs2/blob/combs2prop/tutorials/combs_tutorial.ipynb)
    * An example python script to run combs with biotin is [here](https://github.com/npolizzi/Combs2/blob/combs2prop/tutorials/files/HPC_scripts/biotin/run_design.py)
* Various lab members have written scripts which use Combs for design:
    * Jody has made a detailed explanation of the full design workflow is illustrated with the ligand doxorubicin in the repo [polizzilab/doxo](https://github.com/polizzilab/doxo)
    * Jerry has scripts to run a parameter sweep of combs [here](https://www.dropbox.com/sh/rvirl090gx0u04l/AACEtLCa3e_ZRf_7JURt4jCLa?dl=0). Note that this is with a fixed ligand placement!

## RFDiffusion

### Installation Details

workstation installation path: `/nfs/polizzi/shared/programs/design/RFdiffusion/`

github: https://github.com/RosettaCommons/RFdiffusion

pulled and maintained by: `jmou`

last date pulled: 4/01/23

### Usage and Example Scripts

- if you don't want to install the environment yourself, you can use `/nfs/polizzi/jmou/miniconda3/envs/SEnv` - I also added prody to this environment
- see github and example scripts at https://github.com/RosettaCommons/RFdiffusion/tree/main/examples 
- RFdiffusion uses hydra to parse inputs. The full set of available options are in the config file [here](https://github.com/RosettaCommons/RFdiffusion/blob/main/config/inference/base.yaml).
- using the `inpaint_seq` option generally has given lower quality results, i.e. backbone irregularities and larger backbone deviation from the fixed structure

## ProteinMPNN

### Installation Details

workstation installation path: `/nfs/polizzi/shared/programs/design/ProteinMPNN/` 

github: https://github.com/dauparas/ProteinMPNN 

pulled and maintained by: `jmou`

last date pulled: 3/24/23


### Usage and Example Scripts

- the github readme provide a reasonable introduction 
- a number of example scripts can be found in `/nfs/polizzi/shared/programs/design/ProteinMPNN/examples/`
- a full list of run settings can be found in the argparse descriptions of `protein_mpnn_run.py`
- helper scripts are uploaded [here](https://github.com/polizzilab/software-wiki/blob/main/design/proteinMPNN/):
  - [run_mpnn.sh](https://github.com/polizzilab/software-wiki/blob/main/design/proteinMPNN/run_mpnn.sh)
    - example run script for the workstation (adapted from example scripts)
  - [get_unique_seqs.py](https://github.com/polizzilab/software-wiki/blob/main/design/proteinMPNN/get_unique_seqs.py)
    - extract and deduplicate sequence outputs and scores into a dataframe 
    - run using `python get_unique_seqs.py -i path/to/fasta.fa -o path/to/output/`
  - [outputs.ipynb](https://github.com/polizzilab/software-wiki/blob/main/design/proteinMPNN/outputs.ipynb)
    - jupyter notebook to analyze proteinMPNN outputs by making sequence logos, plotting the probabilities and scores 


## AttnPacker

### Installation Details

workstation installation path: `/nfs/polizzi/shared/programs/design/AttnPacker` 

github: https://github.com/MattMcPartlon/AttnPacker/

pulled and maintained by: `jchang`

last date pulled: 11/13/23


### Usage and Example Scripts

- see the readme file at  `/nfs/polizzi/shared/programs/design/AttnPacker/README_polizzi` 


## EVCouplings

workstation installation path: `/nfs/polizzi/shared/miniconda3/envs/evcouplings/` 

github: https://github.com/debbiemarkslab/EVcouplings

pulled and maintained by: `jchang`

last date pulled: 02/01/2024

### Usage and Example Scripts

do `conda activate /nfs/polizzi/shared/miniconda3/envs/evcouplings/`

(I installed this by making a new conda environment, installing pip, and then running pip install of the latest development version .zip)