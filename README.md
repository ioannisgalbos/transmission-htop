# transmission-htop

A tiny live view of your Transmission torrents, with htop-style progress bars.

## What it shows

- One progress bar per torrent (`####------` style) with percent done
- Size on disk, how much has been uploaded, ETA, up/down rates, ratio, and status
- Overall download and upload rates at the top, plus session totals
- Refreshes in place; press **q** to quit

## Requirements

- `transmission-remote` (from the Transmission package)
- A terminal that understands ANSI / curses (`tput`)
- Bash 4+ (CentOS 7 / macOS Homebrew bash are fine; macOS `/bin/bash` 3.2 also works)

## Install on sentinel

```bash
cd /opt
sudo git clone git@github.com:ioannisgalbos/transmission-htop.git
sudo ln -sf /opt/transmission-htop/transmission-htop /usr/local/bin/transmission-htop
```

Or as your user:

```bash
git clone git@github.com:ioannisgalbos/transmission-htop.git ~/transmission-htop
mkdir -p ~/bin
ln -sf ~/transmission-htop/transmission-htop ~/bin/transmission-htop
# ensure ~/bin is on PATH
```

## Usage

```bash
transmission-htop
transmission-htop --help
transmission-htop -i 2
transmission-htop -H 192.168.0.138:9091
```

| Option | Meaning |
|--------|---------|
| `-h`, `--help` | show help |
| `-i`, `--interval SEC` | refresh every SEC seconds (default: 1) |
| `-H`, `--host HOST` | Transmission RPC host (default `localhost:9091`) |
| `-a`, `--auth USER:PW` | RPC username and password, if Transmission requires one |

On sentinel, Transmission listens on port 9091 on the LAN. Running the tool on the server itself uses the default `localhost:9091`.

## How it works

It calls `transmission-remote -l` and `-st` in a loop for the list, rates and session stats, and `transmission-remote -t all -i` for each torrent's total uploaded amount. It shows the same columns as `-l` (ID, Done, Have, ETA, Up, Down, Ratio, Status, Name) plus an Uploaded column, with a progress bar, and draws on the alternate screen like htop, so nothing is left in your scrollback when you quit. Bars use plain ASCII (`#` / `-`) so it works over SSH without fancy fonts.
