# qce26 notebooks

- `homework/grover_proj_empty.ipynb` — Quantum Algorithms (qalgo) homework question sheet.
- `homework/drag_cr_proj_empty.ipynb` — Quantum Control (qctrl) homework question sheet.
- `proj/single_qubit_example.ipynb`, `proj/two_qubit_example.ipynb` — SQDMetal chip-design examples.
- `asset/` — all figures referenced by the notebooks.
- `environment.yml` — conda spec derived from `sqdmetal_env.yml` (build pins and `prefix:` removed, `pyqpanda3` added, `pandas` aligned to SQDMetal's requirement; SQDMetal itself must be installed from source, see below).

## Setup

    conda env create -f environment.yml
    conda activate sqdmetal_env

`SQDMetal` is not published on PyPI. Install it from its source repo into the same environment:

    git clone https://github.com/sqdlab/SQDMetal.git
    pip install --no-deps -e SQDMetal

`--no-deps` keeps pip from re-resolving the versions pinned in `environment.yml` (notably `numpy<2`, required by `quantum-metal==0.5.3.post1`). The module imported by the notebooks is `SQDMetal`; `qiskit_metal` comes from `quantum-metal`.

Further requirements that are **not** Python packages:

- Install **AWS Palace** separately (e.g. via Spack) and set `path_to_palace` in both example notebooks before running the simulations.
- The qalgo notebook needs a valid OriginQ API key for cloud jobs; never commit the key.

If the conda solve fails on another platform, relax or drop the exact pins in `environment.yml`.

## Citation

If you use these notebooks, you can cite our work:

F. P. Nugraha, J. Liu, and Q. Shao, “A Graduate-Level Hands-On Course: From Design to Fabrication of Superconducting Quantum Chip Using Free and Open-Source Tools,” in IEEE International Conference on Quantum Computing and Engineering (QCE) 2026. DOI is still not available since the conference just concluded less than 3 months ago.
