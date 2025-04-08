# Installation on Windows

This page outlines the steps necessary to install and configure LLM-Distillery on a Windows system.

## 1. Clone the Repository

First, open Command Prompt (or PowerShell) and run:

```sh
git clone https://github.com/golololologol/LLM-Distillery
cd LLM-Distillery
```

## 2. Set Up the Virtual Environment

Inside the repository folder, run the batch script:

```sh
open_venv.bat
```

This command creates and activates a virtual environment automatically.

## 3. Install Prerequisites

Ensure you have the following installed on your system:

- **Python 3.10+** (pipeline developed on [3.10.11](https://www.python.org/downloads/release/python-31011/))
- **NVIDIA CUDA Toolkit 11.8+** (e.g., [CUDA 11.8](https://developer.nvidia.com/cuda-11-8-0-download-archive) or [CUDA 12.1](https://developer.nvidia.com/cuda-12-1-0-download-archive))

## 4. Install the Required Packages

Within your activated virtual environment, install these packages:

### PyTorch

Install **PyTorch 2.2.0+** (2.2.0 is recommended):
- [PyTorch 2.2.0](https://pytorch.org/get-started/previous-versions/#v220)
- [Latest version](https://pytorch.org/get-started/locally/#start-locally)

### Exllamav2

Install **Exllamav2 0.0.19+** (0.2.7 is recommended). Choose the proper release based on your system configuration (CUDA Toolkit, PyTorch, Python, and Windows):
- [Exllamav2 Releases](https://github.com/turboderp/exllamav2/releases)

### Flash Attention

For **Flash Attention 2 2.4.2+** (2.5.2 is recommended):

- If your setup uses **Python 3.10.x** and **torch 2.2.0**, run:

  ```sh
  pip install https://github.com/bdashore3/flash-attention/releases/download/v2.5.2/flash_attn-2.5.2+cu122torch2.2.0cxx11abiFALSE-cp310-cp310-win_amd64.whl
  ```

- Otherwise, check [this page](https://github.com/bdashore3/flash-attention/releases) for a wheel that matches your environment.

### Final Step: Install Other Dependencies

Finally, install the remaining packages with:

```sh
pip install -r requirements.txt
```

Your Windows setup is now complete, and you’re ready to run LLM-Distillery.