# Combs2
# Qbits 
# RFDesign (hallucination & inpainting)
# Framediff

# ProteinMPNN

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



