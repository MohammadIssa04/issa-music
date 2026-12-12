# Architecture

[Back to the README](../README.md)

One library, one server, several screens. Every client talks to the same self-hosted, Subsonic-compatible music server, so nothing depends on a paid streaming service.

## How the pieces connect

```mermaid
flowchart TB
  SRV[Self-hosted music server<br/>Subsonic-compatible]
  PH[Phone app<br/>Kotlin · Media3] --> SRV
  TV[Android TV app] --> SRV
  WEB[Web player] --> SRV
  WIN[Windows app] --> SRV
  PH -->|Bluetooth| CAR[BMW iDrive screen]
```

## Why a self-hosted server

- The library is mine and does not disappear from a catalogue
- The same account and the same library work on the phone, in the car, on the TV, on the web and on Windows
- Nothing is sent to a third party
