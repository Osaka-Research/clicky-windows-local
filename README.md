# Auto (`clicky-windows-local`)

**A local-first AI screen & voice companion for Windows—offline Whisper speech-to-text, a capture-excluded streaming reply panel, and Claude vision with a single API key.**

[![Release](https://img.shields.io/github/v/release/Osaka-Research/clicky-windows-local)](https://github.com/Osaka-Research/clicky-windows-local/releases/latest)
[![.NET 8](https://img.shields.io/badge/.NET-8.0-512BD4?logo=dotnet)](https://dotnet.microsoft.com/download/dotnet/8.0)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11%20%7C%20macOS-0078D6)](#repository-layout)
[![License: MIT](https://img.shields.io/github/license/Osaka-Research/clicky-windows-local)](LICENSE)
[![Stars](https://img.shields.io/github/stars/Osaka-Research/clicky-windows-local?style=social)](https://github.com/Osaka-Research/clicky-windows-local/stargazers)

```mermaid
flowchart LR
    HK["Global Hotkey<br/>(Ctrl+Shift+1..4)"] --> CAP["Capture<br/>Mic / WASAPI Loopback / Screen"]
    CAP --> STT["Local Whisper.net<br/>(CPU or CUDA 12.x)"]
    CAP -. "Optional offload" .-> SRV["Auto.Server<br/>(ASP.NET Core)"]
    STT --> LLM["Claude API<br/>(Anthropic / Proxy)"]
    SRV --> LLM
    LLM --> UI["Capture-Excluded UI<br/>ReplyWindow + Pointer Dot"]
```

[Quick Start](#quick-start) · [Interaction Modes](#interaction-modes) · [Features](#features) · [How It Works](#how-it-works) · [Configuration](#configuration)

---

## Why This Exists

A fork of [clicky_windows](https://github.com/emreyilmaz46/clicky_windows) (originally ported from [farzaa/clicky](https://github.com/farzaa/clicky)) that removes AssemblyAI and ElevenLabs cloud dependencies, adds speaker-loopback and one-tap screen Q&A modes, and excludes both the reply panel and pointer overlay from screen capture.

| Capability | `clicky_windows` | `clicky-windows-local` (`Auto`) |
|---|---|---|
| **Speech-to-text** | AssemblyAI (cloud WebSocket) | **Local Whisper** (`whisper.cpp` via `Whisper.net`, offline) |
| **Response output** | ElevenLabs TTS (cloud audio) | **Live reply panel** (`ReplyWindow`, top-right, real-time text stream) |
| **API keys required** | 3 (Anthropic + AssemblyAI + ElevenLabs) | **1** (Anthropic or compatible `ClaudeProxyUrl`, or 0 with `Auto.Server`) |
| **Screen-share privacy** | Standard windows | **Capture-excluded** (`WDA_EXCLUDEFROMCAPTURE` on Windows 10 2004+) |
| **Interaction modes** | Action (mic + screen) | **4 modes**: Action, Answer, System Audio (continuous loopback), Screenshot Q&A |
| **Remote GPU offload** | None | **Included `Auto.Server`** ASP.NET Core backend + experimental `Auto.Mac` |

---

## Features

- **Offline Whisper transcription**: Buffers raw 16 kHz mono PCM16 audio and transcribes locally on CPU or NVIDIA CUDA GPU (`Whisper.net` 1.7.4), automatically discarding common Whisper silence hallucinations such as `[BLANK_AUDIO]` and `[INAUDIBLE]`.
- **Hidden from screen shares**: Both `ReplyWindow` and `OverlayWindow` call `SetWindowDisplayAffinity(WDA_EXCLUDEFROMCAPTURE)` on Windows 10 2004+, keeping transcripts, answers, and the pointer dot invisible to screen capture.
- **Flicker-free `[POINT:x,y:label]` streaming**: `CompanionManager` holds back partial `[` sequences during SSE streaming so coordinate tags never appear in the reply panel before driving the spring-animated overlay dot.
- **Four dedicated hotkeys**: Separate shortcuts for screen-aware pointing, no-screenshot voice Q&A, continuous speaker-loopback listening (`WasapiLoopbackCapture` with auto-calibrated silence detection), and zero-mic Screenshot Q&A.
- **Optional remote GPU server (`Auto.Server`)**: Offload Whisper transcription and Claude calls to another machine over HTTP with Bearer token auth (`ServerAuthToken`) and per-session conversation history isolation.
- **Per-user Windows installer**: Package a self-contained `AutoSetup.exe` via Inno Setup (`installer/Auto.iss`) with no UAC prompt or pre-installed .NET runtime required.

---

## Interaction Modes

All four hotkeys are registered globally via `HotkeyService` and labeled with mode-specific accent colors in the reply panel:

| Mode | Default Hotkey | Trigger | Audio Source | Screenshot | Pointer Dot | Best For |
|---|---|---|---|---|---|---|
| **Action** | `Ctrl+Shift+1` | Hold, speak, release | Microphone | Captured & sent | Yes | Screen-aware questions & UI pointing |
| **Answer** | `Ctrl+Shift+2` | Hold, speak, release | Microphone | Never captured | No | Pure Q&A without sharing your screen |
| **System Audio** | `Ctrl+Shift+3` | **Toggle** on/off | Speakers (WASAPI loopback) | Never captured | No | Live reaction to calls or videos (auto-cuts turns after 900 ms silence) |
| **Screenshot Q&A** | `Ctrl+Shift+4` | **Tap** (fires on key-down) | None | Captured & sent | Yes | Answering every question currently visible on screen |

---

## Quick Start

### 1. Install or build from source

Download the latest release from [GitHub Releases](https://github.com/Osaka-Research/clicky-windows-local/releases/latest), or build locally with the [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0) on Windows 10/11 (x64):

```powershell
git clone https://github.com/Osaka-Research/clicky-windows-local.git
cd clicky-windows-local
dotnet run --project AutoWindows.csproj
```

### 2. Configure your API key

On first launch (or whenever `AnthropicApiKey` is blank and `UseRemoteServer` is false), the **Settings** dialog opens automatically:

- Enter your **Anthropic API key** (or set a custom **Base URL** for an Anthropic-compatible proxy).
- Choose your **Claude model** (default: `claude-sonnet-4-6`) and **Whisper model size** (default: `medium.en`).
- Or check **Use a remote Auto server instead** and enter your `Auto.Server` URL and token.

Settings can be reopened anytime from the system tray icon (**Settings...**).

### 3. Run your first turn

- Hold `Ctrl+Shift+1` (Action) or `Ctrl+Shift+2` (Answer), speak, and release.
- Press `Ctrl+Shift+3` once to start continuous **System Audio** listening; press `Ctrl+Shift+3` again to stop.
- Tap `Ctrl+Shift+4` for instant **Screenshot Q&A**.

> **Note:** On the first transcription run, `LocalWhisperService` downloads the selected GGML model once (e.g., ~1.5 GB for `medium.en`, ~140 MB for `base.en`) to `%LOCALAPPDATA%\Auto\whisper-models\`, so it persists across rebuilds and upgrades.

---

## Whisper Models & GPU Acceleration

### Model Sizes

Configure `WhisperModelSize` in Settings: `tiny`, `tiny.en`, `base`, `base.en`, `small`, `small.en`, `medium`, or `medium.en`.

- **`.en` models** lock Whisper to English (`"en"`) and improve accuracy at the same model size.
- **Multilingual models** (without `.en`) switch Whisper to `"auto"` language detection.
- Drop to `small.en` or `base.en` for lower latency on CPU-only machines.

### NVIDIA CUDA Requirement

`AutoWindows.csproj` and `Auto.Server.csproj` bundle both CPU and CUDA (`Whisper.net.Runtime.Cuda` `1.7.4`) runtimes and automatically prefer CUDA when available.

- **Exact CUDA major version required:** `ggml-cuda-whisper.dll` links against **`cudart64_12`** (**CUDA Toolkit 12.x**, not 13.x). Verify what your build links against with:
  ```powershell
  Select-String -Path runtimes\cuda\win-x64\ggml-cuda-whisper.dll -Pattern 'cudart64_\d+' -Encoding Ascii
  ```
- Multiple CUDA Toolkit major versions can be installed side by side under `C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\`. If the wrong CUDA major version is installed, `WhisperFactory.FromPath()` can fail inside native DLL loading without throwing a managed exception. Check driver compatibility with `nvidia-smi`.

---

## How It Works

### Pipeline Overview

1. **Hotkey & Audio Capture**: Push-to-talk modes buffer raw 16 kHz mono PCM16 bytes in memory (`AudioCaptureService` via NAudio WASAPI) until release—eliminating realtime WebSocket complexity and turn-detection races. System Audio mode calibrates a 600 ms ambient noise floor and segments turns automatically after 900 ms of silence.
2. **Inference (`IInferenceBackend`)**:
   - `LocalInferenceBackend`: Transcribes locally with `LocalWhisperService`, then streams Claude SSE responses via `ClaudeService`.
   - `RemoteInferenceBackend`: Sends audio/requests to `Auto.Server` over HTTP.
3. **Overlay & Reply Panel**: `TranscriptReady` displays the recognized speech immediately before Claude finishes responding, `ReplyChunkReceived` streams clean text, and `PointReceived` triggers two-phase Computer Use coordinate refinement and flies the spring-physics pointer dot to the target.

### Repository Layout

| Path | Description |
|---|---|
| `AutoWindows.csproj` | Windows WPF + WinForms tray application (`net8.0-windows10.0.22000.0`, x64) |
| `Auto.Core/` | Shared platform-agnostic logic (`CompanionManager`, `ClaudeService`, `LocalWhisperService`, `AppSettings`) |
| `Auto.Server/` | Optional ASP.NET Core remote inference server (`GET /`, `POST /transcribe`, `POST /respond`, `POST /detect-element`) |
| `Auto.Mac/` | Experimental Avalonia 11 macOS client (`sox` + Carbon hotkeys — see [Auto.Mac/README.md](Auto.Mac/README.md)) |
| `installer/` | Inno Setup packaging script (`Auto.iss`) and build docs ([installer/README.md](installer/README.md)) |
| `settings.example.json` | Example JSON configuration template |

### Running `Auto.Server` (Optional Remote Offload)

Host Whisper + Claude on a GPU machine for thin clients:

```powershell
dotnet run --project Auto.Server/Auto.Server.csproj
```

On first run, `Auto.Server` writes a template `%APPDATA%\AutoServer\settings.json`. Set `AnthropicApiKey` and a strong `ServerAuthToken` (clients send `Authorization: Bearer <token>`) before exposing the server beyond `localhost`.

---

## Configuration

Settings are stored per app in `%APPDATA%\<AppFolderName>\settings.json` (`Auto` on Windows, `AutoMac` on macOS, `AutoServer` on the server), and logs are written to `auto.log` in the same folder.

| Key | Default | Description |
|---|---|---|
| `AnthropicApiKey` | `""` | Anthropic API key (unused when `UseRemoteServer` is `true`) |
| `ClaudeProxyUrl` | `""` | Optional custom Anthropic-compatible API base URL (defaults to `https://api.anthropic.com/v1/messages`) |
| `ClaudeModel` | `"claude-sonnet-4-6"` | Claude model identifier |
| `WhisperModelSize` | `"medium.en"` | GGML model size (`tiny`, `tiny.en`, `base`, `base.en`, `small`, `small.en`, `medium`, `medium.en`) |
| `UseRemoteServer` | `false` | Offload transcription and Claude requests to `Auto.Server` |
| `RemoteServerUrl` | `""` | Base URL of your `Auto.Server` instance (e.g. `https://clicky.example.com`) |
| `RemoteServerToken` | `""` | Bearer token matching the server's `ServerAuthToken` |
| `ServerAuthToken` | `""` | Shared secret checked by `Auto.Server` (`Authorization: Bearer <token>`) |
| `HotkeyModifiers` / `HotkeyVirtualKey` | `6` / `49` (`Ctrl+Shift+1`) | Action mode hotkey (Win32 modifier flags / VK code on Windows; Carbon codes on macOS) |
| `AnswerHotkeyModifiers` / `AnswerHotkeyVirtualKey` | `6` / `50` (`Ctrl+Shift+2`) | Answer mode hotkey |
| `SystemAudioHotkeyModifiers` / `SystemAudioHotkeyVirtualKey` | `6` / `51` (`Ctrl+Shift+3`) | System Audio mode toggle hotkey |
| `ScreenshotQaHotkeyModifiers` / `ScreenshotQaHotkeyVirtualKey` | `6` / `52` (`Ctrl+Shift+4`) | Screenshot Q&A tap hotkey |
| `SystemAudioInputDeviceName` | `""` | macOS only: virtual CoreAudio input device for loopback (e.g. `"BlackHole 2ch"`) |
| `ShowCursorOverlay` | `true` | Show the floating cursor-trailing dot overlay |

---

## Building the Windows Installer

Requires [Inno Setup 6](https://jrsoftware.org/isinfo.php) (`winget install JRSoftware.InnoSetup`). See [installer/README.md](installer/README.md) for details.

```powershell
dotnet publish AutoWindows.csproj -c Release -r win-x64 --self-contained true -o publish\win-x64
iscc installer\Auto.iss
```

Produces a per-user `installer-output\AutoSetup.exe` with Start Menu and optional desktop shortcuts.

---

## License

Licensed under the [MIT License](LICENSE).

If this project saved you time, consider giving it a star so others can find it.
