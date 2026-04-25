# Install

## Environment

```bash
git clone https://github.com/zju3dv/GVHMR
cd GVHMR

uv python install 3.10
uv venv --python 3.10
source .venv/bin/activate
uv sync
# to install gvhmr in other repo as editable, try adding "python.analysis.extraPaths": ["path/to/your/package"] to settings.json
```

The default environment now targets the official `cu130` PyTorch wheels, which are a better match for newer Blackwell GPUs.

`pytorch3d` and `chumpy` are included in the project dependencies. The project-level `uv` configuration also patches two common upstream packaging issues:

- `chumpy` needs `pip` available in its build environment
- `pytorch3d` is built from GitHub with GPU-oriented build flags enabled

If you install the project on a clean machine, `uv sync` should usually be enough.

If you previously installed a CPU-only `pytorch3d` build in the same environment, remove it first and reinstall against the current GPU stack:

```bash
export FORCE_CUDA=1
export MAX_JOBS=4
export TORCH_CUDA_ARCH_LIST="8.9+PTX"

uv pip uninstall --python .venv/bin/python pytorch3d
uv pip install --python .venv/bin/python --no-build-isolation --no-cache \
  "git+https://github.com/facebookresearch/pytorch3d.git"
```

CUDA toolkit examples:

Arch Linux / pacman:
```bash
sudo pacman -S --needed cuda
export CUDA_HOME=/opt/cuda
export PATH=$CUDA_HOME/bin:$PATH
```

Ubuntu / Debian / apt:
```bash
sudo apt update
sudo apt install cuda-toolkit
export CUDA_HOME=/usr/local/cuda
export PATH=$CUDA_HOME/bin:$PATH
```

The CUDA package manager guidance above follows NVIDIA's Linux installation guide, which recommends the `cuda-toolkit` meta-package for apt-based installs:
https://docs.nvidia.com/cuda/archive/13.0.0/cuda-installation-guide-linux/index.html

### Optional: DPVO (not recommended if you want fast inference speed)
```bash
cd third-party/DPVO
wget https://gitlab.com/libeigen/eigen/-/archive/3.4.0/eigen-3.4.0.zip
unzip eigen-3.4.0.zip -d thirdparty && rm -rf eigen-3.4.0.zip
uv pip install torch-scatter -f "https://data.pyg.org/whl/torch-2.9.0+cu130.html"
uv pip install numba pypose
# Use the CUDA toolkit path that matches your distro installation method.
uv pip install -e .
```

## Inputs & Outputs

```bash
mkdir inputs
mkdir outputs
```

**Weights**

```bash
mkdir -p inputs/checkpoints

# 1. You need to sign up for downloading [SMPL](https://smpl.is.tue.mpg.de/) and [SMPLX](https://smpl-x.is.tue.mpg.de/). And the checkpoints should be placed in the following structure:

inputs/checkpoints/
├── body_models/smplx/
│   └── SMPLX_{GENDER}.npz # SMPLX (We predict SMPLX params + evaluation)
└── body_models/smpl/
    └── SMPL_{GENDER}.pkl  # SMPL (rendering and evaluation)

# 2. Download other pretrained models from Google-Drive (By downloading, you agree to the corresponding licences): https://drive.google.com/drive/folders/1eebJ13FUEXrKBawHpJroW0sNSxLjh9xD?usp=drive_link

inputs/checkpoints/
├── dpvo/
│   └── dpvo.pth
├── gvhmr/
│   └── gvhmr_siga24_release.ckpt
├── hmr2/
│   └── epoch=10-step=25000.ckpt
├── vitpose/
│   └── vitpose-h-multi-coco.pth
└── yolo/
    └── yolov8x.pt
```

If you want a scripted download path for the demo checkpoints and neutral body models, install `aria2c` first and run:

```bash
mkdir -p inputs/checkpoints/body_models/smpl inputs/checkpoints/body_models/smplx
mkdir -p inputs/checkpoints/{dpvo,gvhmr,hmr2,vitpose}
bash download.sh
```

On Arch Linux:

```bash
sudo pacman -S --needed aria2
```

On Ubuntu / Debian:

```bash
sudo apt update
sudo apt install aria2
```

**Data**

We provide preprocessed data for training and evaluation.
Note that we do not intend to distribute the original datasets, and you need to download them (annotation, videos, etc.) from the original websites.
*We're unable to provide the original data due to the license restrictions.*
By downloading the preprocessed data, you agree to the original dataset's terms of use and use the data for research purposes only.

You can download them from [Google-Drive](https://drive.google.com/drive/folders/10sEef1V_tULzddFxzCmDUpsIqfv7eP-P?usp=drive_link). Please place them in the "inputs" folder and execute the following commands:

```bash
cd inputs
# Train
tar -xzvf AMASS_hmr4d_support.tar.gz
tar -xzvf BEDLAM_hmr4d_support.tar.gz
tar -xzvf H36M_hmr4d_support.tar.gz
# Test
tar -xzvf 3DPW_hmr4d_support.tar.gz
tar -xzvf EMDB_hmr4d_support.tar.gz
tar -xzvf RICH_hmr4d_support.tar.gz

# The folder structure should be like this:
inputs/
├── AMASS/hmr4d_support/
├── BEDLAM/hmr4d_support/
├── H36M/hmr4d_support/
├── 3DPW/hmr4d_support/
├── EMDB/hmr4d_support/
└── RICH/hmr4d_support/
```
