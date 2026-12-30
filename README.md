# Winfetch configuration

My [Winfetch](https://github.com/kiedtl/winfetch) setup, which prints system information in PowerShell.

## What it shows

OS, computer, the current time (a custom line), uptime, CPU, GPU, memory, every disk and the weather. CPU, memory, disk and battery use a bar with text.

## Install

```powershell
git clone https://github.com/Ka1Thakkar/winfetch-config.git
Copy-Item winfetch-config\config.ps1 $HOME\.config\winfetch\config.ps1
```

This replaces your current config, so back it up first.

The logo is an image at `~/.config/winfetch/winfetch.jpg`, which is not in this repo. Add your own there or change `$image` in `config.ps1`. An ASCII logo is in `ascii.txt`.

Then run:

```powershell
winfetch
```
