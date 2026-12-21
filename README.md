# Maritime Emissions — downloads

> [!WARNING]
> **Not an official tool.** Maritime Emissions is an independent calculation aid. It is not made, approved or
> endorsed by the European Union, the European Commission, EMSA or any national authority, and it is not connected
> to THETIS-MRV or the Union Registry. Results can contain mistakes: official MRV, EU ETS and FuelEU Maritime
> reports go through your accredited verifier and the official EU systems. The app is provided as it is, without
> any guarantee; you use its results at your own risk. The app asks you to confirm this the first time it opens.

A Windows desktop app that calculates **EU MRV**, **EU ETS** and **FuelEU Maritime** figures for a fleet: CO₂ per
voyage, ETS allowances and cost, FuelEU GHG intensity, compliance balance and penalty. Every figure shows how it was
worked out and which official value it used.

This repository only holds the installers. The app checks it for new versions and offers them in an update pop-up.

## Download

Get the newest **`MaritimeEmissions-Setup-X.Y.Z.exe`** from
[**Releases → Latest**](https://github.com/ismaeil86a-lang/maritime-emissions-releases/releases/latest).

## Install

1. Run the installer. No administrator rights are needed; Python is included.
2. Windows may show **"Windows protected your PC"** because the installer is not code-signed yet:
   click **More info → Run anyway**.
3. Open **Maritime Emissions** from the Start menu (or the desktop shortcut, if you chose one).

## Updates

The app looks here a few seconds after it starts (it sends nothing about you or your data). When a new version is
out, it downloads it in the background and then shows what is new with **Restart and update**: one click, and the
app closes, updates and opens again by itself. **Later** and **Skip this version** are there too. Updating keeps
your ships, data, check marks and installer choices, and backs up the database first. You can turn the check off in
**Settings → Updates**.

Each release has the installer's **SHA-256** checksum, in the notes and in a `.sha256` file. The app checks the
download against it before running it.
