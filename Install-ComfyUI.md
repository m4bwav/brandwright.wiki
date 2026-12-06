**ComfyUI is needed only for pictures.** brandwright uses it for `gen`, `sweep` and `ref`, which draw mock-ups with your trained brand LoRA, and optionally for `caption --vlm comfyui`. ComfyUI is a free program that runs AI image models on your own graphics card. Capture, tokens and HTML mock-ups work without it.

## Hardware

The base models brandwright draws with (Z-Image, FLUX.2 Klein, Qwen-Image) want an NVIDIA graphics card. All were run here on a 16 GB RTX 5060 Ti. Smaller cards may work with the smaller models or fp8 files (not tested here). Plan on tens of gigabytes of disk for the models.

## Do you already have it?

If ComfyUI is running, open <http://127.0.0.1:8188> in a browser; you should see its node editor. From a terminal you can ask its API:

```sh
curl http://127.0.0.1:8188/system_stats
```

If it prints a JSON reply with `"comfyui_version"`, skip to [Get the model files](#get-the-model-files). If it says it could not connect, ComfyUI is not running or not installed.

## Windows

The official desktop app is the simplest route.

1. Go to <https://www.comfy.org/download> and click the Windows download (it needs an NVIDIA card).
2. Run the installer. It asks where to keep models and files; pick a drive with room.
3. When the window opens, ComfyUI is running.

Or with winget:

```sh
winget install --id Comfy.ComfyUI-Desktop --exact
```

The portable build from <https://github.com/Comfy-Org/ComfyUI/releases> works as well: unpack it and run `run_nvidia_gpu.bat`.

## macOS

Not tested on macOS; written from <https://docs.comfy.org/installation/desktop/overview>, read 2026-12-06. The desktop app needs an Apple Silicon Mac. The models brandwright uses were only run on NVIDIA cards.

## Linux

Not tested on Linux; follow the manual install at <https://docs.comfy.org/installation/manual_install>, read 2026-12-06 (a git clone, then `pip install -r requirements.txt` in a virtual environment).

## Get the model files

Each base model needs three files in ComfyUI's `models` folders: a diffusion model, a text encoder and a VAE. [Training](Training#generating-with-the-lora) lists the file names for each graph. ComfyUI's **Templates** menu offers the matching image templates, and opening one offers to download its files.

After training, copy the LoRA you picked into ComfyUI's `models/loras` folder with `bw.py pick --to <ComfyUI>/models/loras`, or set `BRANDWRIGHT_COMFY_LORAS` to that folder once.

## Point brandwright at it

New kits use `http://127.0.0.1:8188` unless you set `BRANDWRIGHT_COMFY`, for example to a second PC:

```sh
# Windows (PowerShell), for this terminal only
$env:BRANDWRIGHT_COMFY = "http://192.168.1.20:8188"
# macOS and Linux
export BRANDWRIGHT_COMFY=http://192.168.1.20:8188
```

A kit keeps its own address in `brand.json` ([Kit layout](Kit-Layout)). `caption --vlm comfyui` reads `BRANDWRIGHT_COMFYUI` or `--comfyui` instead, and its default is port 8199, so pass `--comfyui http://127.0.0.1:8188` for a standard install.

## Check the install

```sh
curl http://127.0.0.1:8188/system_stats
```

The start of the reply, from Windows 11 on 2026-12-06. `bw.py doctor` checks the same address and printed `ComfyUI http://127.0.0.1:8188: up` here.

```text
{"system": {"os": "win32", "ram_total": 65939009536, "ram_free": 12087214080, "comfyui_version": "0.44.2", ...
```

## If something goes wrong

- `doctor` says ComfyUI is down: it is not running, or runs on another port. Start it, or set `BRANDWRIGHT_COMFY`.
- ComfyUI rejects the prompt naming a missing file: the base model's files are not in `models`, or have other names. Add them, or set the names in `brand.json` under `comfy_models`.
- Out of memory partway through: close other GPU jobs (training holds the card), or try a smaller base model.
- More in [Troubleshooting](Troubleshooting).
