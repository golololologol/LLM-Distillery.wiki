# LLM-Distillery Wiki


This project focuses on distillation of one or multiple teacher language models into a single student model. The goal is to collect general knowledge of various teacher models and encapsulate it into a more compact and efficient student model.


# Table of Contents 
- [Getting Started](#getting-started) 
- [Prerequisites](#prerequisites) 
- [Installation](#installation) 
- [What to do next?](#what-to-do-next) 
- [Contributing](#contributing) 
- [License](#license)


# Getting Started

## Prerequisites

Before you start, ensure you have the following installed:

- Python 3.10+ (pipeline is being developed on [3.10.11](https://www.python.org/downloads/release/python-31011/)):\
  https://www.python.org/downloads/
  
- NVIDIA CUDA Toolkit 11.8+:\
  [11.8](https://developer.nvidia.com/cuda-11-8-0-download-archive), [12.1](https://developer.nvidia.com/cuda-12-1-0-download-archive)

## Installation

Clone the repository:

```sh
git clone https://github.com/golololologol/LLM-Distillery

cd LLM-Distillery
```

**For Linux:**
```sh
chmod +x open_venv.sh
./open_venv.sh
```
**For Windows:** Inside the folder, run `open_venv.bat`.

This will create a virtual environment, and will open a terminal with the activated venv for you.
 
### Now manually install the following packages into the venv:

- ### PyTorch 2.2.0+ (2.2.0 is recommended):
[2.2.0](https://pytorch.org/get-started/previous-versions/#v220), [newest](https://pytorch.org/get-started/locally/#start-locally)
  
- ### Exllamav2 0.0.19+ (0.2.7 is recommended):
Choose the correct version for your particular setup of CUDA Toolkit, PyTorch, Python, and OS\
https://github.com/turboderp/exllamav2/releases

- ### bitsandbytes 0.41.3+ (0.45.1 is recommended):
**For Linux**: You can skip this step, and get to the next one straight away.\
**For Windows**: Manually install `bitsandbytes 0.45.1`+ from [here](https://github.com/bitsandbytes-foundation/bitsandbytes/releases/tag/continuous-release_main) using the following command:
```sh
pip install --no-deps https://github.com/bitsandbytes-foundation/bitsandbytes/releases/download/continuous-release_main/bitsandbytes-0.45.1-py3-none-win_amd64.whl
```

- ### Flash Attention 2 2.4.2+ (2.5.2 is recommended):
**For Linux**: Go through [here](https://github.com/Dao-AILab/flash-attention/releases) and install a fitting _**abiFALSE**_ wheel.\
**For Windows**: If you have python 3.10.x and torch 2.2.0, then use the below command, else lurk through [here](https://github.com/bdashore3/flash-attention/releases) to find a fitting wheel.
```sh
pip install https://github.com/bdashore3/flash-attention/releases/download/v2.5.2/flash_attn-2.5.2+cu122torch2.2.0cxx11abiFALSE-cp310-cp310-win_amd64.whl
```

### Now finally, install all other necessary packages into the venv:
```sh
pip install -r requirements.txt
```


# What to do next?

Check out this page to prepare everything for your first distillation run: [[Preparations for the first start]]


# Contributing

Contributions are welcome! Feel free to open issues or submit pull requests.


# License

This project is licensed under Apache License 2.0. See the [LICENSE](https://github.com/golololologol/LLM-Distillery/blob/main/LICENSE) file for more details.