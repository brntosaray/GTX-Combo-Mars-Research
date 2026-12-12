# GTMedia GTX Combo — Mars (Android 9) Community Research

**Community:** [Discussions](https://github.com/brntosaray/GTX-Combo-Mars-Research/discussions) · [Welcome topic](docs/COMMUNITY_WELCOME.md) · [Issues](https://github.com/brntosaray/GTX-Combo-Mars-Research/issues)

**Independent community documentation • GTMedia GTX Combo • Amlogic S905X3 • Android 9 / Mars firmware**

> **Status as of 12 December 2026:** Active research. Most of the originally open Mars problems on the tested GTX Combo now have operator-tested corrections; blind scan and a few recording cases remain open. This is independent community research, not an official firmware release.

## Technical cooperation

We welcome technical cooperation with GTMedia and with the Mars firmware engineering team, to reproduce the remaining issues, validate the tested corrections and evaluate them for future official releases. Selected corrections and sanitized test evidence can be shared through an agreed technical channel. **This project does not sell anything and does not ask contributors for payment.**

## Current status — 12 December 2026

All results below were observed on **one tested GTX Combo** running Mars 3.5.1 (GTC Mars build installed on GTX hardware). They are operator-tested results, not a universal compatibility guarantee.

| Area | Current state | Evidence |
| --- | --- | --- |
| DVB-S/S2 satellite | Working; breakups seen on some transponders with the stock frontend were corrected | Operator-tested |
| DVB-T/T2 terrestrial | Working | Operator-tested |
| Frontend driver | A frontend rebuilt from source, using the open GTX Linux work (credit: Captain / openATV) as reference, runs on normal boot; satellite, terrestrial, signal bar and subtitles work | Operator-tested |
| Picture-in-Picture (SAT + terrestrial) | Works in both directions (terrestrial main + satellite PiP, and the reverse) | Operator-tested |
| Recording and timeshift | Satellite and terrestrial recording work; satellite timeshift file grows and normal operation returns on exit | Operator-tested |
| Recording on certain services | Some services still refuse to record; cause not established | **Open** |
| Raw recording of scrambled services | Experimental: record without descrambling when no key is present | **Under evaluation** |
| Fan at power-off | Fan stops at power-off and starts again at boot | Operator-tested |
| Front-panel display at power-off | Display goes dark at power-off; box wakes normally from the remote | Operator-tested |
| LAN MAC address changing on each boot | Correction installed; long-term confirmation pending | **Validation pending** |
| Blind scan | Works with the stock frontend; with the source-built frontend it finds far fewer services and can leave the tuner without signal until reboot | **Open regression** |
| Timeshift trick play (FF/REW) | Not fully validated | **Open** |
| Internal SATA | Read errors with several drives; works on external USB | **Not established** |
| Bluetooth remote color keys, IR F1 key | Corrected | Historical operator report |
| Other boards, GT Combo (GTC) | Not verified | **Not verified** |

## Related upstream GTX development

Captain and the openATV team deserve full credit for their native GTX Combo Linux port, DVB/media integration and recovery/USB boot tools. Their open work is the main reference for the source-built frontend research on Mars. See the [OpenATV field report](https://github.com/brntosaray/GTX-Combo-OpenATV-Research/blob/main/docs/CAPTAIN_OPENATV_R4_2026-11-28.md).

## Purpose

Share technical observations from work on the **GTMedia GTX Combo** and make firmware regressions, known-good configuration identifiers, remote mappings and reproducible bug reports easier to review. **GT Combo and GTX Combo must not be assumed hardware/firmware equivalent.**

This public repository is **strictly separate** from the operator's private engineering workspace. It also deliberately does not combine Android Mars fixes with the separate [CoreELEC](https://github.com/brntosaray/GTX-Combo-CoreELEC-Research) and [OpenATV/Enigma2](https://github.com/brntosaray/GTX-Combo-OpenATV-Research) research.

See [firmware and version notes](docs/FIRMWARE_BASELINES.md), [DVB findings](docs/DVB_FRONTEND.md), [Bluetooth remote](docs/BLUETOOTH_REMOTE.md), [IR F1](docs/IR_F1_REMOTE.md), [signal indicator](docs/SIGNAL_QUALITY.md), [power management](docs/POWER_MANAGEMENT.md), and [help wanted](docs/HELP_WANTED.md).

## Evidence levels

The November documents were transcribed from earlier operator conversations. Since late November, results come from direct testing on the receiver. Each result keeps its evidence label; see the [evidence policy](docs/EVIDENCE_POLICY.md). Older statements are corrected with dated notes, not silently rewritten.

## Publication and safety boundaries

- **Not distributed:** proprietary Android/Mars firmware, OTA files, extracted applications, kernel module binaries (`.ko`), DTB/DTBO/partition images, private device logs, personal information or recovery packages.
- An identifier or SHA-256 hash **does not** grant permission to redistribute a file.
- There are **no runnable system-patching, bootloader, flash or driver-replacement scripts** here.
- Never apply build-mismatched FE / DTBO combinations or remove a functioning satellite frontend based on these notes.
- **No project-wide redistribution license is assigned yet.**

Independent research, unaffiliated with GTMedia. Contributions are welcome as sanitized observations, source-level analysis and maintainable fixes.
