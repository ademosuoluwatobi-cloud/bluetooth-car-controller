# Bluetooth Car Controller

![Interface](https://img.shields.io/badge/Interface-Web_Bluetooth-0D9488?style=flat-square) ![Protocol](https://img.shields.io/badge/Protocol-BLE_GATT-2563EB?style=flat-square) ![Controls](https://img.shields.io/badge/Controls-Keyboard_and_touch-1E293B?style=flat-square)

A browser control panel for a car that accepts single-character drive commands over Bluetooth Low Energy. Pair a compatible receiver, steer from the keyboard or on-screen pad, and check each command in the log.

[Controller source](index.html) · [Connection steps](#connect) · [Command map](#command-map)

<img src="controller.png" width="330" alt="Car controller in its disconnected state">

## Connect

1. Serve this directory from HTTPS or localhost. For a local preview run `python -m http.server 8000 --bind 127.0.0.1` and open http://localhost:8000 in a browser supporting Web Bluetooth.
2. Lift the drive wheels before testing. Choose Connect and select the BLE device. The picker filters for HC- names. A matching name alone does not establish compatibility. A receiver limited to classic serial Bluetooth cannot expose the BLE characteristic used here. The controller requests service `FFE0` and characteristic `FFE1`.
3. Send Stop first. Confirm that the receiver understands the command and test one direction at a time. Disconnect after stopping.

## Command map

| Keyboard | Payload | Drive command |
|---|---|---|
| ↑ or W | U | Forward |
| ↓ or S | D | Reverse |
| ← or A | L | Left |
| → or D | R | Right |
| Space | S | Stop |

The browser writes one UTF-8 character per command. Keyboard release is not a stop command. The log proves that the browser issued a command, not that a wheel moved. Implement a timeout on the receiver and keep a physical cutoff available.

## Files

`index.html` is the single implementation. The [old filename](bluetooth-car-controller.html) redirects there to preserve bookmarks. This repository contains the browser client. The receiver firmware and a physical BLE test are separate requirements.
