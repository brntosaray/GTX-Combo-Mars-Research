<!-- Discussion topic title: Welcome — GTMedia GTX Combo Mars research, EMO MARS FIX and community collaboration -->

# Welcome to GTX Combo Mars research

Hello everyone, I'm **EMO**. This public project is dedicated to **GTMedia GTX Combo (Amlogic S905X3)** research on Android 9 / Mars, including driver behavior, remote-control input and verified or historically reported repairs.

## Current work
- **Status (12 December 2026):** satellite, terrestrial, Picture-in-Picture, recording, fan and front-panel behavior now have operator-tested corrections on our GTX Combo with Mars 3.5.1. Blind scan and a few recording cases are still open. See the [README](../README.md) for the current table. No repair package is hosted here.
- **DVB-S/S2 and DVB-T/T2:** Historical operator tests recorded working configurations and OTA-related regressions. Exact matched binaries/configuration sets require their original test evidence for wider reproducibility.
- **Remote control:** Bluetooth keylayout/colored-button and IR F1 corrections were reported as successful.
- **Signal quality:** Application display scaling was investigated.
- **Still open:** blind scan with the source-built frontend, recording on certain services, and independent validation on other GTX boards.

## Join the research
Please share your exact **GTX Combo** model/board revision, Mars version/build date, symptoms, sanitized logs, what you tested, and whether the result is reproducible. **GT Combo and GTX Combo are not automatically firmware-compatible.**

Use **[Issues #1](https://github.com/brntosaray/GTX-Combo-Mars-Research/issues/1)** for an existing collaboration thread; start a new issue for an isolated reproducible bug. Use Discussions for questions, ideas and community updates.

Useful docs: [Mars research overview](../README.md) · [DVB frontend](DVB_FRONTEND.md) · [Bluetooth remote](BLUETOOTH_REMOTE.md) · [Help wanted](HELP_WANTED.md).

**Please do not post proprietary firmware/APKs/.ko files, partition dumps, private identifiers, credentials or copyright-protected recordings.**

This is independent community research and is not an official GTMedia support channel.

— **EMO**
