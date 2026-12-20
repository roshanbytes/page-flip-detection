twKkt4CIbZUwUe3T

# Page Flip Detection

Predicts whether a page is being flipped from a single frame of a phone camera video.

## Setup

```bash
conda env create -f environment.yml
conda activate page-flip-detection
python -m pip install -e .
```

On a computer whose NVIDIA driver supports CUDA 13, conda installs the CUDA build of PyTorch. On any other computer, it installs the CPU build.

Then add the dataset as described in [data/raw/README.md](data/raw/README.md).
