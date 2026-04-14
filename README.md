# Moara | Adaptive Voice-to-Action OS Daemon

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)

## 1. Executive Summary
Moara is a low-latency, OS-level background service designed to eliminate keyboard-driven friction. It translates natural language voice commands into deterministic system actions, keyboard macros, and text input through a locally optimized inference pipeline.

## 2. The Problem: Mechanical Friction
Built to address physical limitations and RSI (Repetitive Strain Injury), Moara provides an accessibility-first alternative to traditional HIDs (Human Interface Devices). The engineering focus is on **near-zero latency** and **high-accuracy semantic mapping**.

## 3. System Design
Moara utilizes a dual-process architecture to balance real-time audio processing with UI responsiveness.



- **Audio Engine (C++):** Real-time capture and local STT inference using `whisper.cpp`.
- **Logic & UI (Go/Wails):** Manages the application lifecycle, configuration, and the **SQLite** persistence layer.
- **Input Driver:** Direct interaction with Windows API (User32.dll) and Linux `uinput` for kernel-level event injection.

## 4. Key Engineering Features
- **Semantic Aliasing:** User-defined dynamic mappings (e.g., "Run Irú" -> `os.exec(iru.exe)`).
- **Adaptive Acoustic Model:** Local ML feedback loop that refines transcription based on user corrections.
- **SQLite Persistence:** Atomic, local storage for user macros and entity mappings.

## 5. Build Requirements
- **Windows:** MSVC compiler, WinUser.h headers.
- **Linux:** GCC, PulseAudio/PipeWire development libs.
- **Go:** 1.21+ (Wails CLI).

---
