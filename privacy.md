---
layout: default
title: Privacy policy
permalink: /privacy/
---

# amu privacy policy

Last updated: 8 December 2026

amu is a game emulator for Android and iPhone. This page says what data amu handles and where that data goes.

## amu sends nothing to the developer

amu has no accounts, no ads, no analytics, and no tracking. It contains no third-party code for ads, analytics, or crash reporting.

If you allow it in your phone's settings, Google or Apple can share crash reports with the developer. Those reports come from Android or iOS, not from amu.

## Your games and saves stay on your phone

amu keeps your games, BIOS files, saves, and controller settings in its private storage on your phone. amu does not upload these files to the developer or to any other service.

If your phone's backup is on, Android or iOS can copy some of these files to your Google or Apple account. Google's or Apple's privacy terms cover that backup.

## Cover art lookup sends a game title to GitHub

To show box art on the shelf, amu downloads pictures from the libretro-thumbnails project on `raw.githubusercontent.com`. Each request goes to an HTTPS address that contains the game's system and title. amu takes the title from its built-in list of game names or from the game's file name.

GitHub receives each request with your IP address and the standard headers of any web request. Those headers can name your phone's model, operating system version, and language. GitHub's privacy statement covers that data. amu adds no other data to the request.

## The add-games page stays on your Wi-Fi network

amu can run a web server on your phone on port 8723 so a browser on the same Wi-Fi network can list, add, or remove games and BIOS files. The address contains a random code. amu refuses any request without that code. Closing amu always stops the server.

The page uses plain HTTP, which is not encrypted. Use it only on a network that you trust. The page loads nothing from the internet.

## Bluetooth sends the add-games address to a computer that you pick

amu can send the add-games address to a nearby computer over Bluetooth LE. The computer must run a bledrop receiver. amu looks for receivers only while **Add games** is open, and it sends only to the computer that you tap. The message contains the address and the sender name "amu". amu encrypts the message to a key that the computer publishes.

On Android 11 and older, Android requires the location permission for a Bluetooth scan. amu does not read your location.

amu also reads which game controllers are connected, with their names and battery levels, to show them on screen. That information stays on your phone.

## Changes to this policy

This page changes when amu starts to handle data in a different way. The date at the top shows the last change.

## Contact

Developer: Albert Lai (amu on Google Play and the App Store).

Send questions about this policy to [kayulai2+amu@gmail.com](mailto:kayulai2+amu@gmail.com).
