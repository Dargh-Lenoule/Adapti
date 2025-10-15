# Adapti — Lightweight package managing script

an enhanced apt wrapper for older jailbroken iOS devices (tested on 9.3.5) 

## About

Adapti is a POSIX shell script that provides a prettier, more user-friendly front-end to `apt`/`dpkg` on jailbroken iOS devices (originally written for iOS 9.3.5), reducing all that variety of commands to just `pkg`. It adds colored output, icons and compact command names while still calling the standard apt/dpkg utilities under the hood.

## Requirements

- A jailbroken iOS device (script written/tested for iOS 9.3.5)
- Standard Debian userland tools available on the device:
  - `apt-get`, `apt-cache`, `dpkg` (which by default should be there if you have a jailbroken ios device)
  - `grep`, `awk`, `sed`, `find`, `printf` (which you can install with a couple of packages)
  - an sh-compatible shell (the script is POSIX shell)

## Key features

- Pretty-printed, colored output with icons for better readability
- Short aliases for common apt operations (install/remove/update/upgrade)
- Search helper with options to limit to package names or descriptions, use regex, and toggle case sensitivity
- Convenience commands: `list`, `show`, `depends`, `cleanup`

## Usage

Run the script directly or place within /usr/local/bin (recommended) and make sure to make it executable - `chmod +x pkg`:


## Commands

- `install` / `-I` — installs one or more packages
- `remove` / `-R` — removes packages; `--purge` supported
- `update` / `-U` — runs `apt-get update`
- `upgrade` / `-Up` — runs `apt-get upgrade -y`
- `search` / `-Ss` — search packages (options: `-n`, `-d`, `-r`, `-i`)
- `list` / `-L` — `--installed` (default) or `--available`
- `show` / `-S` — display `apt-cache show` for a package
- `depends` / `-D` — display `apt-cache depends` for a package
- `cleanup` / `-C` — cleans apt cache and runs `apt-get autoremove`

## Notes & tips

- Colors and icons are done with ANSI escape sequences; if your terminal does not support colors, output may include raw escape codes.
- The script traps temporary files on exit; still, be careful if you modify it to avoid leaving artifacts.
