**Ollama is optional.** brandwright uses it for one command, `caption`, which asks a local vision model to describe each training picture. You can write captions by hand, or use `--vlm comfyui` instead.

## Do you already have it?

Open a terminal (Windows: press Start, type `PowerShell`, press Enter. macOS: press Cmd+Space, type `Terminal`, press Enter. Linux: Ctrl+Alt+T) and run:

```sh
ollama --version
```

If it prints `ollama version is` and a number, skip to [Pull the caption model](#pull-the-caption-model). If it prints `'ollama' is not recognized` or `command not found`, install it below.

## Hardware

`caption` uses `qwen3-vl:8b` unless you name another model with `--model` or the `BRANDWRIGHT_VLM` variable. That model is about 6 GB and runs well on an 8 GB graphics card or better; `qwen3-vl:4b` (about 3 GB) suits smaller cards. Both were pulled and listed on this PC, 2026-12-06.

## Windows

1. Go to the official download page, <https://ollama.com/download/windows>, and click **Download for Windows**.
2. Run `OllamaSetup.exe` and click **Install**. Ollama starts in the system tray when it finishes.
3. Close the terminal and open a new one.

Or with winget:

```sh
winget install --id Ollama.Ollama --exact
```

## macOS

Not tested on macOS; written from <https://ollama.com/download/mac>, read 2026-12-06.

1. Download the app from that page, open the `.zip`, and drag **Ollama** into Applications.
2. Open it once; it adds the `ollama` command.

## Linux

Not tested on Linux. The official guide at <https://docs.ollama.com/linux>, read 2026-12-06, offers a manual install from a release archive; follow its "Manual install" steps.

## Pull the caption model

```sh
ollama pull qwen3-vl:8b
```

This downloads several gigabytes once. Then check the server answers:

```sh
curl http://localhost:11434/api/version
```

## Check the install

```sh
ollama --version
```

```text
ollama version is 0.40.19
```

That is from Windows 11 on 2026-12-06; `curl http://localhost:11434/api/version` printed `{"version":"0.40.19"}`.

## If something goes wrong

- `caption` fails with `Connection refused`: Ollama is not running. Start the Ollama app, or run `ollama serve` in its own terminal.
- `model "qwen3-vl:8b" not found`: run `ollama pull qwen3-vl:8b`, or pass `--model` with a model you have (`ollama list` shows them).
- Ollama on another machine: set `BRANDWRIGHT_OLLAMA` to its address, such as `http://192.168.1.20:11434`, or pass `--host`.
- More in [Troubleshooting](Troubleshooting).
