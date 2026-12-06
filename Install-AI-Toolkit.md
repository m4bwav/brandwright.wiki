brandwright writes the training config, but the training itself is done by a separate program: **ai-toolkit** (by Ostris, MIT licensed). Only `train --run` needs it. Without it, `bw.py train` still writes the config, which you can run on another machine.

## What you need first

- **An NVIDIA graphics card.** ai-toolkit trains on NVIDIA cards with CUDA. How much memory the card needs depends on the model: the image LoRA runs here used a 16 GB RTX 5060 Ti. Cards with less memory may work on smaller models or with low-memory settings, not tested here. A Mac (Apple Silicon) is experimental upstream and not tested here; AMD cards are not supported by the steps below.
- **A current NVIDIA driver.** Check with `nvidia-smi` (below). If it is missing or old, get the driver for your card from <https://www.nvidia.com/en-us/drivers/> and restart. You do not install CUDA itself: the PyTorch download below brings what it needs.
- **Git** (<https://git-scm.com/downloads>) and **[Python](Install-Python)** 3.10 or later; ai-toolkit recommends 3.12.
- **Disk space.** Base models alone are tens of gigabytes.

## Check the card

```sh
nvidia-smi --query-gpu=name,driver_version,memory.total --format=csv
```

```text
name, driver_version, memory.total [MiB]
NVIDIA GeForce RTX 5060 Ti, 621.47, 16311 MiB
```

That is from Windows 11 on 2026-12-06. `bw.py doctor` reads the same card details.

## Windows

These steps follow the manual install in ai-toolkit's README (<https://github.com/ostris/ai-toolkit#manual-installation>, read 2026-12-06). The README also offers a newer one-click manager (`run_windows.bat`), marked experimental there and not tested here.

1. Open PowerShell in the folder that should hold ai-toolkit (for example `D:\AI`).
2. Download it and make its own Python environment:

   ```sh
   git clone https://github.com/ostris/ai-toolkit.git
   cd ai-toolkit
   python -m venv venv
   .\venv\Scripts\activate
   ```

3. Install PyTorch with CUDA first, then the rest. Copy the exact `torch` line from the README, since its versions change; on 2026-12-06 it read:

   ```sh
   pip install --no-cache-dir torch==2.13.0 torchvision==0.28.0 torchaudio==2.11.0 --index-url https://download.pytorch.org/whl/cu130
   pip install -r requirements.txt
   ```

   This downloads several gigabytes.

## macOS

Not tested on macOS. ai-toolkit's README marks Apple Silicon support experimental, through its manager script `run_mac.zsh`; read <https://github.com/ostris/ai-toolkit#installation>, 2026-12-06.

## Linux

Not tested on Linux; written from the same README, read 2026-12-06. The steps match Windows with `python3` and `source venv/bin/activate` in place of `.\venv\Scripts\activate`.

## Check the install

With the environment active, ask PyTorch whether it sees the card:

```sh
python -c "import torch; print(torch.__version__, torch.cuda.is_available(), torch.cuda.get_device_name(0))"
```

```text
2.13.0+cu130 True NVIDIA GeForce RTX 5060 Ti
```

That is from this PC on 2026-12-06 (Python 3.12.14 in the venv). `False` means PyTorch cannot use the card; see [Troubleshooting](Troubleshooting#ai-toolkit).

## Tell brandwright where it is

Set `BRANDWRIGHT_AI_TOOLKIT` to the ai-toolkit folder, or pass `--toolkit` to `train`:

```sh
# Windows (PowerShell), for this terminal only
$env:BRANDWRIGHT_AI_TOOLKIT = "D:/AI/ai-toolkit"
# macOS and Linux
export BRANDWRIGHT_AI_TOOLKIT=~/ai-toolkit
```

`bw.py doctor` then shows the folder instead of `ai-toolkit: not found`.

## Models

ai-toolkit downloads the base model the config names the first time it trains, often from Hugging Face. Some bases need you to accept a licence on Hugging Face and log in first (`huggingface-cli login`); check the base's licence before training, since the kit's LoRAs inherit its terms.
