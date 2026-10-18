# Getting Started: Linux

## Download

Get the package for your distribution (`.deb`, `.rpm`, Flatpak or tarball) from the [Releases page](https://github.com/gm5dna/open-rig-programmer/releases).

Install steps for each package type: [README Install](https://github.com/gm5dna/open-rig-programmer/blob/main/README.md#install).

First connection, once it's installed: [README First use](https://github.com/gm5dna/open-rig-programmer/blob/main/README.md#first-use).

## Serial permissions

Before `rigprog` can open a real radio's serial port, your user must join the `dialout` group, and you must tell ModemManager to leave the radio alone. See [Linux serial setup: 1. Join the dialout group](https://github.com/gm5dna/open-rig-programmer/blob/main/docs/linux-setup.md#1-join-the-dialout-group) for the steps.

## Next

- [The grid](The-Grid) — editing memories
- [Reading and writing](Reading-and-Writing) — the read/write/verify flow
- [Unverified writes](Unverified-Writes) — opt-in consent for radios that aren't hardware-verified

_As of v1.11.1 (commit ad2197d)._
