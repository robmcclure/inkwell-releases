# Inkwell

A fountain pen collection tracker for your own computer. Your collection stays on your machine.

**Inkwell is in private testing, and these builds are for invited testers only.** If you were
sent here, thank you. Please don't pass this page or the downloads on; if someone else would like
to try it, ask them to get in touch at hello@inkwell-the-app.com. Inkwell is proprietary: receiving a
copy is for evaluation and gives no right to redistribute it.

**Open this page on the computer you're installing on.** If you scanned the QR code with your
phone, send yourself this address and open it there:
**github.com/robmcclure/inkwell-releases**

<img src="download-qr.png" alt="QR code that opens this page" width="160">

This page's QR code, for opening it on another device.

Current version: **1.71.0**

## See it first

A 7-minute tour of Inkwell, with no sound. It plays in your browser or on your phone.

[![Watch the Inkwell demo](demo/poster.jpg)](https://robmcclure.github.io/inkwell-releases/demo/)

**[Watch the demo](https://robmcclure.github.io/inkwell-releases/demo/)**

## Mac

[**Download for Mac**](https://github.com/robmcclure/inkwell-releases/releases/latest/download/Inkwell-mac-arm64.dmg)

- For Macs with Apple silicon (M1 or later).
- Open the download and drag Inkwell into Applications. It's signed and checked by Apple, so it
  opens without warnings.
- Before you start: read the [Mac testing guide](TESTING.md).

## Windows

[**Download for Windows**](https://github.com/robmcclure/inkwell-releases/releases/latest/download/Inkwell-Setup-windows-x64.exe)

- For 64-bit Windows 10 or 11.
- The installer isn't signed yet, so Windows shows **"Windows protected your PC"**. Click
  **More info**, then **Run anyway**. Only do this for a file you downloaded from this page.
- Before you start: read the [Windows testing guide](TESTING-WIN.md).

## Updates

Once installed, Inkwell checks this page for new versions and updates itself when you quit it.
You won't need to download it again.

## Checking your download

To confirm a download is exactly the published file, compare its SHA-256 fingerprint with the
one below. On a Mac: `shasum -a 256 <file>` in Terminal. On Windows: `certutil -hashfile <file>
SHA256` in Command Prompt.

- Mac (`Inkwell-mac-arm64.dmg`, 1.71.0): `89fdc896b25e18047e673dd3bf06926d081b5a14af33e742c7dda510ec9ef57f`
- Windows (`Inkwell-Setup-windows-x64.exe`, 1.71.0): `cb453737e0876bb7e4414961c0e83b5e5000306f14763a7e5e53881b7a1b4358`

## Privacy

GitHub counts how many times each file is downloaded. That number is all Inkwell's author sees:
no names, no IP addresses. The app itself sends nothing about you anywhere, and nothing about
your collection beyond what's described here. It goes online for four things only: checking this
page for updates; when you import an order, fetching the product photos that order links to from
the retailer's site; when you click Update from ECB in Settings, downloading the European Central
Bank's public exchange rates; and, when you click Look up properties, searching Vanness Pens and
Mountain of Ink for an ink, which sends them that ink's brand and colour and nothing else.

[All versions and release notes](https://github.com/robmcclure/inkwell-releases/releases)
