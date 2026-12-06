You need **Python 3.10 or later** to use brandwright. Its script, `bw.py`, is what the agent runs to capture a site, pull its design tokens, render mock-ups and drive training. Two Python packages add the browser and picture commands; see [the packages section](#add-the-two-packages).

## Do you already have it?

Open a terminal (Windows: press Start, type `PowerShell`, press Enter. macOS: press Cmd+Space, type `Terminal`, press Enter. Linux: Ctrl+Alt+T) and run:

```sh
python --version
```

On macOS and Linux, try `python3 --version` too. If it prints `Python 3.10` or any later version, skip to [Getting started](Getting-Started). If it prints an older version, or an error such as `'python' is not recognized` or `command not found`, install it below.

## Windows

1. Go to the official download page, <https://www.python.org/downloads/windows/>, and click the newest "Windows installer (64-bit)".
2. Run the downloaded file. On the first screen, tick **Add python.exe to PATH** at the bottom, then click **Install Now**.
3. When it says "Setup was successful", click **Close**.
4. Close the terminal and open a new one, so it sees the new PATH.

If you prefer the command line, Windows 10 and 11 ship with winget, Microsoft's package manager, which installs the same python.org build:

```sh
winget install --id Python.Python.3.14 --exact
```

## macOS

Not tested on macOS; written from the official guide at <https://docs.python.org/3/using/mac.html>, read 2026-12-06.

1. Go to <https://www.python.org/downloads/macos/> and download the newest "macOS 64-bit universal2 installer".
2. Open the `.pkg` file and click through the installer.
3. Open a new Terminal window and use `python3` (macOS has no plain `python` command).

## Linux

These steps are for Debian and Ubuntu.

Most Ubuntu and Debian installs already have Python 3. If not:

```sh
sudo apt update
sudo apt install python3 python3-pip
```

Use `python3` where this wiki writes `python`. Other distributions: not tested; use your package manager's `python3` package.

## Check the install

```sh
python --version
```

```text
Python 3.14.6
```

That is from Windows 11 on 2026-12-06; Ubuntu 26.04 printed `Python 3.14.4` for `python3 --version`. Any 3.10 or later works.

## Add the two packages

Playwright drives a browser for `login`, `capture` and `render`. Pillow handles pictures for `prep`, `score` and `sheet`. Install both with Python's own installer:

```sh
python -m pip install playwright pillow
```

Playwright needs a browser. Add `--channel msedge` (Windows has Edge already) or `--channel chrome` to those commands to use the one you have, so nothing more downloads. With neither, fetch Playwright's own copy once:

```sh
python -m playwright install chromium
```

Then run `python bw.py doctor` from the plugin's `skills/brandwright/scripts` folder. On this PC on 2026-12-06 it printed, among other lines:

```text
brandwright 0.2.1  python 3.14.6  win32
  Pillow 12.3.0: prep, score and sheet work
  Playwright installed: capture, login and render work (add --channel msedge or chrome to use an installed browser)
```

## If something goes wrong

- `'python' is not recognized` (Windows) means Python is not on the PATH. Run the installer again, choose **Modify**, then **Next**, and tick **Add Python to environment variables**. Open a new terminal.
- Typing `python` opens the Microsoft Store: that is a Windows shortcut, not Python. Install from python.org as above, or turn the shortcut off in Settings, Apps, Advanced app settings, App execution aliases.
- `error: externally-managed-environment` from pip on Linux: make a virtual environment first (`python3 -m venv ~/.venvs/bw`, then `source ~/.venvs/bw/bin/activate`) and run the pip line inside it.
- More in [Troubleshooting](Troubleshooting).
