Errors a missing or wrong prerequisite gives, and their fixes. Run `python bw.py doctor` first: it says which parts this machine can run. For training errors, see [Training](Training#troubleshooting).

## Python

- **`'python' is not recognized as the name of a cmdlet`** (Windows) or **`python: command not found`** (macOS, Linux). Python is missing or not on the PATH. See [Install Python](Install-Python). On macOS and Linux, try `python3`.
- **Typing `python` opens the Microsoft Store.** A Windows shortcut stands in for Python. Install it from python.org ([Install Python](Install-Python#windows)).
- **`SyntaxError` when `bw.py` starts.** The Python is older than 3.10. Install a newer one.

## Playwright and Pillow

- **`No module named 'playwright'`** or **`No module named 'PIL'`**. Run `python -m pip install playwright pillow` with the same `python` that runs `bw.py` ([Install Python](Install-Python#add-the-two-packages)).
- **`Executable doesn't exist` from Playwright.** It has no browser. Add `--channel msedge` or `--channel chrome`, or run `python -m playwright install chromium`.
- **The site never finishes loading, or shows a sign-in page in the screenshots.** Run `bw.py login` first and sign in yourself, then capture. If the site blocks automation, save screenshots by hand and use `bw.py import`.

## ComfyUI

- **`doctor` says ComfyUI is down.** See [Install ComfyUI](Install-ComfyUI#if-something-goes-wrong).

## ai-toolkit

- **`ai-toolkit not found: pass --toolkit PATH or set BRANDWRIGHT_AI_TOOLKIT`.** See [Install ai-toolkit](Install-AI-Toolkit#tell-brandwright-where-it-is).
- **`torch.cuda.is_available()` prints `False`.** PyTorch cannot use the card. Update the NVIDIA driver, then reinstall the `torch` line from ai-toolkit's README inside its venv.

## Ollama

- **`caption` cannot connect.** See [Install Ollama](Install-Ollama#if-something-goes-wrong).
