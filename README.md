# Pribadi DeX

**Your Galaxy phone's DeX desktop, in a window on Linux.**

Plug in your phone, press **Start DeX**, and work on the real Samsung DeX desktop with your computer's screen, keyboard and mouse. Free and open source.

> **Early days.** Pribadi DeX is being designed and has no release yet. This page describes what we are building.

## What it will do

- **Real DeX**, not a mirrored phone screen, without root and without installing an app on your phone
- **Guided setup** that shows exactly what to tap on your phone
- **USB or Wi-Fi**, with pairing by QR code
- **Clean exit**: your phone goes back to how it was
- **Private**: no account, no telemetry, no cloud

## Three ways to use it

| | Desktop app | Omarchy plugin | CLI |
|---|---|---|---|
| Works on | Any Linux distribution | Omarchy | Any Linux distribution |
| Feels like | A native app, with DeX inside its window | A panel in your bar, with DeX in a scrcpy window | One command, with DeX in a scrcpy window |
| Needs | Nothing else | The CLI and its tools, installed with one button | `scrcpy` and adb |

Pick any one. They have the same features. The app keeps all its tools to itself, so nothing else is added to your system.

*Pribadi* is the Indonesian word for "personal".

## What you will need

- Linux on a computer with a working graphics driver
- A Samsung Galaxy phone with DeX and Android 11 or newer, with USB debugging turned on (Pribadi DeX shows you how)

So far, starting real DeX from Linux has been verified on one phone only: a Galaxy S25 with Android 17 and One UI 9.0, connected by USB. Other phones and Wi-Fi connections are untested.

## How it is built

The app, the CLI and their shared core are written in [Rust](https://www.rust-lang.org), and the Omarchy plugin in QML. All of them stream from the phone with [scrcpy](https://github.com/Genymobile/scrcpy).

## License

[MIT](LICENSE). Pribadi DeX is not affiliated with or endorsed by Samsung. Samsung, Galaxy and Samsung DeX are trademarks of Samsung Electronics Co., Ltd.
