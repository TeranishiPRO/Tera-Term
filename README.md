# Tera-Term
Tera Term is a free, open‑source terminal emulator for Windows (latest stable release: 5.7.1) that supports SSH, Telnet, and serial communication.
<div align="center">

# ❖ Tera Term — Open-Source SSH, Serial & Telnet Terminal Emulator ❖

**Lightweight, High-Precision Terminal Emulator (`VT100` / `xterm` / `UTF-8`), Serial COM Port Console & Scriptable Macro Automation Suite for Windows.**

*Trusted by network engineers, embedded developers, and system administrators for Cisco/Juniper CLI management, UART/RS-232 hardware debugging, SSH2 tunneling, and automated TTL scripting.*


</div>

---

## 🔍 Overview & Purpose

**Tera Term** is a fast, reliable, and free **open-source terminal emulator for Windows**. Engineered for network architects, embedded firmware developers, and DevOps specialists, it provides rock-solid connectivity over **Serial RS-232 / USB-UART COM ports**, **SSH2 (via integrated `TTSSH`)**, **Telnet**, and **Windows Named Pipes**.

Designed for clean, zero-bloat operation with full Unicode (`UTF-8`) rendering and high-speed session logging, Tera Term stands out with its built-in **Tera Term Language (`TTL`) macro engine** for automating repetitive device provisioning and testing workflows.

---

## ✨ Key Capabilities & Features

### 🔌 Serial COM Port & Hardware Debugging
* **Instant Device Detection:** Automatically displays friendly USB-to-Serial adapter names alongside COM port numbers (e.g., `USB-SERIAL CH340 (COM3)`, FTDI, CP210x).
* **Granular Hardware Flow Control:** Fine-tune baud rates, parity, stop bits, **RTS/DTR** signal states, and newline handling (`CR`, `LF`, `CR+LF`) on the fly.
* **File Transfer Protocols:** Native support for **XMODEM, YMODEM, ZMODEM, B-Plus, Quick-VAN, and Kermit** for flashing firmware and bootloaders over serial links.

### 🔐 Modern SSH2 & Post-Quantum Cryptography (`TTSSH`)
* **Next-Gen Key Exchange:** Supports hybrid **post-quantum key exchange (`mlkem768x25519-sha256`, `sntrup761x25519-sha512`)**, `Ed25519`, `ECDSA`, and `RSA` authentication.
* **SCP & Port Forwarding:** Built-in secure file copy (`SCP`), local/remote TCP port forwarding, and SSH jump-host proxying.

### 🤖 Tera Term Language (`TTL`) Macro Automation
* **Built-In Scripting Engine (`ttpmacro.exe`):** Automate auto-login sequences, switch/router provisioning, regression testing, and interactive prompts using `.ttl` scripts.
* **Multicast Command Broadcasting:** Send commands simultaneously across multiple open terminal windows via `sendmulticast`.

### 🖥️ Accurate Terminal Emulation & Logging
* **Full VT & xterm Compatibility:** Emulates `VT100` through `VT382`, `xterm` (256-color / TrueColor), and Dumb terminals with full **Unicode** character width customization.
* **Timestamped Session Logging:** Automatically record raw or plain-text console output with custom `strftime` filenames for auditing and diagnostics.

---

## 💻 Command-Line Parameters & Macro Automation

Launch `ttermpro.exe` directly from scripts, shortcuts, or batch pipelines with flexible CLI flags:

| Parameter | Description |
| :--- | :--- |
| `/C=<port#>` | Connect directly to a specific Serial COM port (e.g., `/C=3`) |
| `/BAUD=<rate>` | Set serial port baud rate (e.g., `/BAUD=115200`) |
| `/ssh /2` | Establish an encrypted SSH2 session |
| `/M=<macro.ttl>` | Launch Tera Term and immediately execute a `.ttl` automation script |
| `/L=<logfile>` | Automatically start logging terminal output to a file |
| `/F=<TERATERM.INI>` | Load a custom portable configuration `.ini` file |

### ⚙️ Practical CLI & Macro Examples

```cmd
:: 1. Connect to USB-UART COM3 at 115200 baud with automatic timestamped logging
ttermpro.exe /C=3 /BAUD=115200 /L="C:\Logs\uart_%Y%m%d_%H%M%S.log"

:: 2. Launch an unattended SSH auto-login and device configuration macro
ttpmacro.exe "C:\Macros\provision_switch.ttl"
```

---

## 🏷️ Keywords & Use Cases

`Tera Term` • `TeraTerm` • `Serial Terminal Windows` • `COM Port Monitor` • `SSH2 Client Windows` • `TTSSH` • `Tera Term Macro TTL` • `Cisco Console Terminal` • `UART RS232 Terminal` • `ZMODEM File Transfer` • `VT100 Emulator` • `PuTTY Alternative` • `Portable Terminal Emulator`
