---
title: "TrackerHub"
category: "Desktop App · Trackers"
date: "2026"
image: "/Portfolio/images/projects/trackerhublogo.png"
tech:
  [
    "Rust",
    "Tauri 2",
    "WebView2",
    "Serial (serialport)",
    "WebSocket",
    "JavaScript",
    "JSON",
    "XML",
  ]
description: "Multi-tracker desktop configurator for Jimi VL03, Suntech and G109, with serial communication, profile library and batch deployment."
---

> **Developer**

**TrackerHub** is a Rust + Tauri desktop app for configuring vehicle trackers from different manufacturers in a single tool. It bridges the web UI and the hardware: the Rust backend opens the serial port, transports the bytes and owns the communication channel, while the UI builds commands, shows device status and logs TX/RX traffic for diagnostics.

---

### 🚀 Key Features

- **Multi-model support:** Jimi VL03 (COM14), Suntech (340UR / ST8310UM) and G109 in separate flows, without mixing each manufacturer's protocol.
- **Integrated serial communication:** connect/disconnect, port and baud-rate selection, command terminal with TX/RX history (pause, clear and copy).
- **Profile library:** VL03 profiles in their own JSON, Suntech `.profile` files and G109 profiles in a versioned canonical JSON (`.trackerhub.json`), with bidirectional conversion to the native ELC XML format.
- **ST8310UM profile editor:** structured editing of the model's 183 simple fields (from metadata spanning 26 groups and 318 fields), with a preview of the changed lines and save-as-copy — preserving unknown fields and the original file.
- **Batch deployment:** serial application of saved profiles to devices, with each model's serial behavior kept in its own layer.

---

### 🛠️ Technical Stack

| Layer                | Technologies                                      |
| -------------------- | ------------------------------------------------- |
| **Desktop**          | Rust, Tauri 2, WebView2 (tao/wry)                 |
| **Device comms**     | serialport, local WebSocket (tungstenite)         |
| **Interface**        | HTML, JavaScript (per-model/protocol modules)     |
| **Profiles**         | Versioned JSON, XML (ELC), `.profile` (Suntech)   |

---

### 💡 Technical Challenges

1. **Heterogeneous protocols:** every manufacturer uses its own syntax, enums and acknowledgements. The fix was one protocol module per model, with byte transport kept in the backend — no guessed commands: a field without a confirmed setter stays unavailable in the UI instead of being sent on assumption.
2. **Lossless conversion:** G109 XML ⇄ JSON conversion preserves unknown extensions and enum values instead of silently dropping them, keeping profile round-trips faithful.
3. **Safe legacy profile editing:** in the Suntech editor, serialization only replaces the tokens the user changed, keeping order, untouched lines and unmapped content intact — and always saving as a reviewable copy.

---

### 📺 Project Demo

![TrackerHub - Configuration and batch deployment interface](/Portfolio/images/projects/trackerhubdemo.png)

_Windows desktop application. Source code available on [GitHub](https://github.com/JPBaccarin/TrackerHub)._
