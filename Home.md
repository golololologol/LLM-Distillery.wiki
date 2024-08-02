# LLM-Distillery Wiki


This project focuses on distillation of one or multiple teacher language models into a single student model. The goal is to collect general knowledge of various teacher models and encapsulate it into a more compact and efficient student model.


## Table of Contents 
- [Getting Started](#getting-started) 
- [Prerequisites](#prerequisites) 
- [Installation](#installation) 
- [What to do next?](#what-to-do-next) 
- [Contributing](#contributing) 
- [License](#license)


## Getting Started

### Prerequisites

Before you start, ensure you have the following installed:

- Python 3.10+ (pipeline was developed on 3.10.11):\
  https://www.python.org/downloads/
  
- NVIDIA CUDA Toolkit 11.8+:\
  [11.8](https://developer.nvidia.com/cuda-11-8-0-download-archive), [12.1](https://developer.nvidia.com/cuda-12-1-0-download-archive)

### Installation

Clone the repository:

```sh
git clone https://github.com/golololologol/LLM-Distillery

cd LLM-Distillery
```

Inside the folder, run `open_venv.bat` for Windows\
For Linux:
```sh
chmod +x open_venv.sh
./open_venv.sh
```

This will create a virtual environment, and will keep the activated venv open for you to manually install the following packages into it:

- PyTorch 2.2.0+ (2.2.0 is recommended):\
  [2.2.0](https://pytorch.org/get-started/previous-versions/#v220), [newest](https://pytorch.org/get-started/locally/#start-locally)
  
- Exllamav2 0.0.19+:\
  Choose the correct version for your particular setup of CUDA Toolkit, PyTorch, Python, and OS\
  https://github.com/turboderp/exllamav2/releases

- bitsandbytes 0.41.2.post2+:\
  For Linux, you can skip this step, and get to the next one straight away.\
  For Windows, manually install `bitsandbytes 0.41.2.post2` from [here](https://github.com/jllllll/bitsandbytes-windows-webui/releases/tag/wheels) using the following command:
```sh
pip install https://github.com/jllllll/bitsandbytes-windows-webui/releases/download/wheels/bitsandbytes-0.41.2.post2-py3-none-win_amd64.whl
```

- Flash Attention 2 2.5.9.post1+:\
  Installation of it can take 30+ minutes, so be prepared to wait
```sh
pip install wheel
pip install flash-attn --no-build-isolation
```

Now finally, install all other necessary packages into the venv:
```sh
pip install -r requirements.txt
```


## What to do next?

Check out this page to prepare everything for your first distillation run: [[Preparations for the first start]]


## Contributing

Contributions are welcome! Feel free to open issues or submit pull requests.


## License

This project is licensed under Apache License 2.0. See the [LICENSE](https://github.com/golololologol/LLM-Distillery/blob/main/LICENSE) file for more details.