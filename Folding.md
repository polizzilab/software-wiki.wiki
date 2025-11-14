# AlphaFold2

### Running Colabfold Single-Sequence on an SBGrid workstation with GPUs

```python
import os
import multiprocessing
import subprocess

def submit_colabfold(path_to_fasta, output_dir, device=0):
    """
    Runs AF2 in single sequence mode.
    Device is the index of the desired device as it appears in nvidia-smi
    """
    gpu_map = {"CUDA_DEVICE_ORDER": "PCI_BUS_ID", "CUDA_VISIBLE_DEVICES": str(device)}
    subprocess.run(f"/nfs/sbgrid/programs/x86_64-linux/colabfold/1.5.2/bin/colabfold_batch {path_to_fasta} {output_dir} --msa-mode single_sequence --overwrite-existing-results".split(), env=gpu_map)

def worker_submit_colabfold(tup):
    fasta_path, output_dir, idx = tup
    os.makedirs(output_dir, exist_ok=True)
    submit_colabfold(fasta_path, output_dir, idx)

if __name__ == '__main__':
    path_to_designs = '...'
    all_fasta_paths = []

    # Assumes number of design fasta files is less than or equal to the number of GPUs.
    for path in os.listdir(path_to_designs):
        fasta_path = os.path.join(path_to_designs, path)
        if os.path.isfile(fasta_path) and fasta_path.endswith('.fasta'):
            all_fasta_paths.append(fasta_path)

    # Submits one file chunk per GPU.
    with multiprocessing.Pool(len(all_fasta_paths)) as p:
        for _ in p.imap(worker_submit_colabfold, [(fasta_path, os.path.join(path_to_designs, f'chunk_{idx}'), idx) for idx, fasta_path in enumerate(all_fasta_paths)]):
            pass
```

# AlphaFold3

AF3 can only run on GPUs with recent CUDA Capability (for us, this means only `npl1` and `np-gpu-2`). To run AF3, you must create an input directory containing the .json files describing the inputs you wish to fold and define an output directory to which AF3 will dump the results.

### AF3 Input Format

##### Protein Ligand Example (No MSA)
```json
{
	"name": "design_0",
	"sequences": [
		{ "protein": {
			"id": "A",
			"sequence": "EDLIKKIKEIIKKLKELGAELEKALDRLKKAAEAKDIEAAEEALAELLKLNEEMLVLLEELKATVEKLLEEVRKIDTPAATKKVEVLEKLLDAINKLIDIVKEGLKILKEVKDLEELEEAIKEVEVLVKEADKYAAEIEEEYAKYLAI",
			"unpairedMsa": "",
			"pairedMsa": "",
			"templates": []
		}}, 
		{ "ligand": {
			"id": "B", 
			"smiles": "Cn1cnc(C[C@H]([NH3+])C(=O)[O-])c1"
		}}
	],
	"modelSeeds": [1],
	"dialect": "alphafold3",
	"version": 1
}
```

##### Fold Two Copies of the Same Sequence (No MSA)
```json
{
	"name": "homodimer-folding",
	"sequences": [
		{ "protein": {
			"id": ["A", "B"],
			"sequence": "EDLIKKIKEIIKKLKELGAELEKALDRLKKAAEAKDIEAAEEALAELLKLNEEMLVLLEELKATVEKLLEEVRKIDTPAATKKVEVLEKLLDAINKLIDIVKEGLKILKEVKDLEELEEAIKEVEVLVKEADKYAAEIEEEYAKYLAI",
			"unpairedMsa": "",
			"pairedMsa": "",
			"templates": []
		}}
	],
	"modelSeeds": [1],
	"dialect": "alphafold3",
	"version": 1
}
```


### Submitting AF3 Jobs
You can submit an AF3 job by making a copy of the following script which I call `submit_af3.sh`.

> [!NOTE]
> The number of diffusion samples, recycles, and diffusion steps used during the predictions of all the `.json` input files is controlled in the last line of the script. See the AF3 GitHub for all of the options and how to change them.

```bash
#!/bin/bash

# Ensure the script exits on any command failure
set -e

# Usage message
usage() {
    echo "Usage: $0 -i INPUT_DIR -o PROJECT_DIR -d CUDA_VISIBLE_DEVICES"
    exit 1
}

# Parse input arguments
while getopts "i:o:d:" opt; do
    case "${opt}" in
        i)
            INPUT_DIR=${OPTARG}
            ;;
        o)
            PROJECT_DIR=${OPTARG}
            ;;
        d)
            CUDA_VISIBLE_DEVICES=${OPTARG}
            ;;
        *)
            usage
            ;;
    esac
done

# Ensure all required arguments are specified
if [ -z "${INPUT_DIR}" ] || [ -z "${PROJECT_DIR}" ] || [ -z "${CUDA_VISIBLE_DEVICES}" ]; then
    usage
fi

# Export environment variables
export ALPHAFOLD_X=3.0.1
export XLA_FLAGS="--xla_gpu_enable_triton_gemm=false"
# Memory settings used for folding up to 5,120 tokens on A100 80 GB.
export XLA_PYTHON_CLIENT_PREALLOCATE=true
export XLA_CLIENT_MEM_FRACTION=0.6
export CUDA_VISIBLE_DEVICES=${CUDA_VISIBLE_DEVICES}

MODEL_DIR=/nfs/polizzi/shared/programs/structpred/alphafold3/weights/
DATABASE_DIR=/programs/local/alphafold/AF3/

# Run the AlphaFold command
time run_alphafold.py --input_dir=${INPUT_DIR} --output_dir=${PROJECT_DIR} --db_dir=${DATABASE_DIR} --model_dir=${MODEL_DIR} --num_recycles=10 --num_diffusion_samples=5 --flash_attention_implementation=xla
```

