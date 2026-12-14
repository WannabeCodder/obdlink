# OBD Link (Android)

A small Android app that reads your car's health through a Bluetooth OBD-II adapter: live sensors, trouble codes
and a log of each drive. This repository only hosts the app's download and update feed.

## Install
1. On the Android phone, open the link below (or scan the QR code from someone's OBD Link app):
   **https://github.com/WannabeCodder/obdlink/releases/latest/download/obdlink-guest.apk**
2. Android asks once to allow installing apps from your browser ("install unknown apps"). Allow it, then Install.
   Android may show a "scanned" or "unknown app" warning the first time; choose Install anyway.
3. Open OBD Link, read the sharing screen, pair your ELM327 Bluetooth adapter in Android's Bluetooth settings
   (PIN usually 1234 or 0000), then connect in the app.

The app keeps itself up to date from this page. The first update may ask for one tap; later ones install by themselves,
never while the phone is connected to the car.

## What it shares
- Nothing is shared until you agree on the first screen.
- The person who gave you the app can read your car's data (sensors, trouble codes, drive logs) from their own
  computer over Tailscale. They cannot clear codes or change anything in the car.
- GPS position in drive logs is **off** unless you turn it on.
- No ads, no tracking, no Google services. Stop sharing any time by turning off Tailscale or uninstalling the app.

## Adapter
Use an ELM327 adapter with **classic Bluetooth** (pairs in Android's Bluetooth settings). Bluetooth-LE-only adapters
sold "for iPhone" are not supported yet.
