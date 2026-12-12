# Issa Music

A private music app I built myself: one app for the phone, the car and the TV, streaming from my own music server at home.

## Screenshots

<p align="center">
  <img src="images/home.webp" width="190" alt="Home screen with mixes and recently played">
  <img src="images/player.webp" width="190" alt="Now playing with synced lyrics">
  <img src="images/search.webp" width="190" alt="Search with typo-tolerant results">
  <img src="images/login.webp" width="190" alt="Sign in to your own server">
</p>

<p align="center"><b>In the car:</b> cover, song and synced lyrics on the BMW iDrive screen</p>

<p align="center">
  <img src="images/car.webp" width="780" alt="Cover screen on the car's iDrive display">
</p>

<p align="center"><sub>Shown with demo songs and a placeholder server address.</sub></p>

## What it does

**Phone**
- Plays music in the background, with media controls on the lock screen
- Cover art, a progress bar and time-synced lyrics while a song plays
- Search across the whole library

**Car (BMW iDrive)**
- Album cover and *previous / now playing / next* shown on the car's own screen
- Track changes pop up as notifications in the car
- Control playback with the iDrive knob and the steering wheel buttons
- Connects by itself a few seconds after the phone joins the car's Bluetooth

**TV**
- A big, remote-friendly screen for Android TV
- Play, pause and skip with the TV remote

**At home**
- Music comes from my own server, so nothing depends on a paid streaming service
- A web player and a Windows app use the same library

## Built with

Kotlin · Android Media3 · Android TV · BMW Apps integration (based on the open-source AAIdrive project) · a self-hosted Subsonic-compatible music server

## Documentation

- [Architecture](docs/architecture.md)
- [Features](docs/features.md)
- [Car integration](docs/car-integration.md)
- [Tech stack](docs/tech.md)

## About this repository

This repository is a showcase only. The source code, the app and the server are private and are not available for download.

---

Made by Mohammad Issa
