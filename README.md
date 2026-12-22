# Phantom Radar

![Phantom Radar](cover.webp)

24 GHz person-tracking radar for the M5 Cardputer ADV with an HLK-LD2450 module wired to the Grove port. Works on a regular single-screen Cardputer ADV, and also drives the AREA512 dual-screen top display when fitted.

## Features
- V-cone radar, up to 3 targets, range 2-6 m, trails, labels, zone alerts
- Calibrate (C), range (D), sensitivity (S), beep toggle (B), pages (P)
- Log/speed and info pages, people counter, SD CSV recording
- 20 alert tones (stock: sonar), volume keys, spacebar lock, Enter unlock
- 10 animated wallpapers including Ember Rise and Christmas

## Install
- Launcher / SD: `phantom-radar-v1-sd.bin`
- USB flash at 0x0: `phantom-radar-v1.bin` (merged, DIO)

## Wiring (LD2450 to Grove)
Cardputer G -> GND, 5V -> 5V, G2 -> module TX, G1 -> module RX. Set the Grove 5V switch OUT for battery power.
