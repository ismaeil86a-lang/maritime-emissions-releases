# Maritime Emissions — downloads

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
out it shows what is new, with **Update now**, **Later** or **Skip this version**. Updating keeps your ships, data
and check marks, and backs up the database first. You can turn the check off in **Settings → Updates**.

Each release has the installer's **SHA-256** checksum, in the notes and in a `.sha256` file. The app checks the
download against it before running it.

## Please note

The app is a calculation aid, not an official tool of the European Union or any authority. Regulatory values come
with their official source and stay marked **not verified** until you tick them as checked in Settings. Check
results with your verifier before you rely on them.
