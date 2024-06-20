# Installation

## Prerequisites

Before you begin, ensure you have met the following requirements:
- You have [miniconda](https://conda.io/miniconda.html) installed on your system

PyCMTensor is available on Conda Forge. You can install it using the following command:

```bash
conda update -n base -c defaults conda
conda install -c conda-forge pycmtensor
```

For isolated development or testing, we recommend installing PyCMTensor in a virtual environment:

```bash
conda create -n pycmtensor -c conda-forge pycmtensor
conda activate pycmtensor
```

You can verify your installation by checking the version of PyCMTensor:

```bash
python -c "import pycmtensor as cmt; print(cmt.__version__)"
```