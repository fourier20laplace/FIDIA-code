# FIDIA: Function-Informed Sequence Design via Inference-Aligned Policy Optimization
## Environment

```sh
conda create -n FIDIA python==3.10.12
conda activate FIDIA
sh setup_env.sh
```
**Note:**
- The `setup_env.sh` script specifies a CUDA version when installing PyTorch and related dependencies. If the specified version does not match your server's CUDA version and the environment installation fails, please adjust accordingly. 
- The script downloads various dependencies to install OpenFold (required by [ESMFold](https://github.com/facebookresearch/esm)). This step is optional if you already have OpenFold or ESMFold installed.
- Please remember to create a `.env` file based on the provided `.env.example` and fill in the necessary environment variables.

## Dataset

Please download the full dataset from [FIDIA-dataset](https://zenodo.org/records/20353469). The model checkpoints have already been placed in `FIDIA/data/ckpt`.

Place the downloaded dataset files (such as `data_bmk.tar.gz`) into the `FIDIA/data` directory, and then extract them.

## Evaluation
```sh
bash scripts/eval.sh
```

## Training
```sh
CUDA_VISIBLE_DEVICES=0,1 accelerate launch --config_file config/multi_gpu.yaml --num_processes=2 src/main.py --config config/FIDIA.py:IAPO --config.run_name_wandb="FIDIA" --config.EXPTAG=$(date +"%Y%m%d_%H%M%S") --config.task=motif

CUDA_VISIBLE_DEVICES=0,1 accelerate launch --config_file config/multi_gpu.yaml --num_processes=2 src/main.py --config config/FIDIA.py:IAPO --config.run_name_wandb="FIDIA_ligand" --config.EXPTAG=$(date +"%Y%m%d_%H%M%S") --config.task=ligand --reward_weights=3.0,4.0,14.0,1.0 --eval_freqs=0.0,0.5
```

To launch the training for ablation studies, use the execution command provided in `FIDIA/scripts/train.sh`.

## License and Acknowledgments

No commercial use of the model or data; see LICENSE for details.
It incorporates code and architecture from the following open-source projects:

* **OpenFold**: Developed by AlQuraishi Laboratory. Licensed under the **Apache License 2.0**. Original repository: [aqlaboratory/openfold](https://github.com/aqlaboratory/openfold).
* **ProteinMPNN**: Developed by Dauparas et al. (Baker Lab). Licensed under the **MIT License**. Original repository: [dauparas/ProteinMPNN](https://github.com/dauparas/ProteinMPNN).

We express our gratitude to the authors for generously sharing their code and weights with the community.
## Citation
Please cite the following paper when referencing FIDIA:

```
@inproceedings{
anonymous2026fidia,
title={{FIDIA}: Function-Informed Sequence Design via Inference-Aligned Policy Optimization},
author={Anonymous},
booktitle={Forty-third International Conference on Machine Learning},
year={2026},
url={https://openreview.net/forum?id=pvbJsa0ia0}
}
```

## Contact
If your submitted issue has not been noticed or there are further questions, please contact s-lmh25@bza.edu.cn.