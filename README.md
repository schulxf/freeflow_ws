<p align="center">
  <img src="assets/flowz-logo.svg" alt="Flowz" width="560">
</p>

<p align="center">
  <strong>Fast hold-to-dictate voice input for Windows.</strong><br>
  Hold <kbd>Ctrl</kbd> + <kbd>Windows</kbd>, speak, release, and Flowz pastes the transcription into the active app.
</p>

<p align="center">
  <a href="#features">Features</a> -
  <a href="#screenshot">Screenshot</a> -
  <a href="#requirements">Requirements</a> -
  <a href="#quick-start">Quick Start</a> -
  <a href="#configuration">Configuration</a> -
  <a href="#packaging">Packaging</a>
</p>

---

## Overview

Flowz is a Windows dictation utility for writing into any focused text field without changing applications. It records microphone audio while the global hotkey is held, sends the recording to an OpenAI-compatible transcription endpoint, and pastes the returned text at the current cursor position.

The default configuration targets Groq's OpenAI-compatible API with the `whisper-large-v3` transcription model. You can point Flowz at another compatible endpoint by changing `base_url`, `transcription_model`, and the API key in the settings window or config file.

Flowz is not affiliated with Wispr Flow or its makers.

## Features

- Global hold-to-dictate workflow with `Ctrl + Windows`.
- FFmpeg-based Windows DirectShow microphone capture.
- Low-latency warm capture mode with configurable pre-roll so early words are less likely to be clipped.
- Optional silence trimming before transcription.
- OpenAI-compatible `/audio/transcriptions` requests, with an optional `/chat/completions` cleanup pass.
- Automatic paste into the active app with optional text clipboard preservation.
- Ready cue, visual status indicator, and tray controls.
- Graphical settings window for provider, microphone, audio, output, startup, and diagnostics.
- Per-user Start with Windows support through the Windows Run key.
- Source and packaging scripts for PyInstaller, Inno Setup, IExpress, or ZIP distribution.

## Screenshot

<p align="center">
  <img src="docs/images/flowz-settings.png" alt="Flowz settings window" width="900">
</p>

## Requirements

For source usage:

- Windows 10 or Windows 11.
- Python 3.10 or newer.
- FFmpeg available on `PATH`, or a configured `ffmpeg_path`.
- `curl.exe` for the default HTTP transport, or set `http_transport` to use Python's standard library request path.
- A microphone supported by FFmpeg's DirectShow input.
- An API key for a Groq/OpenAI-compatible transcription service.

Packaged builds can bundle FFmpeg when `ffmpeg.exe` is available during the build. If FFmpeg is not bundled, users must provide it through `PATH` or `ffmpeg_path`.

## Quick Start

Clone the repository and open it in PowerShell:

```powershell
git clone https://github.com/schulxf/flowz.git
cd flowz
```

Open the settings window:

```powershell
.\Flowz.bat --settings
```

Configure at least:

- API key.
- Base URL, if you are not using the default Groq-compatible endpoint.
- Transcription model.
- Microphone device.

Run Flowz in the foreground:

```powershell
.\Flowz.bat
```

Run Flowz in the background:

```powershell
.\Flowz-Background.bat
```

Stop a background instance:

```powershell
.\Flowz-Stop.bat
```

After Flowz is running, focus any text field, hold `Ctrl + Windows`, speak after the ready cue, and release the keys to transcribe and paste.

## Command Line

Flowz exposes several maintenance and diagnostic commands:

```powershell
.\Flowz.bat --settings
.\Flowz.bat --setup
.\Flowz.bat --config-path
.\Flowz.bat --list-devices
.\Flowz.bat --test-record 3
.\Flowz.bat --test-api
.\Flowz.bat --test-sound
.\Flowz.bat --test-overlay
.\Flowz.bat --test-paste
.\Flowz.bat --stop
```

Some diagnostics intentionally touch local devices or the desktop. `--test-record` records a local WAV sample, `--test-api` calls the configured provider, `--test-overlay` opens the visual indicator, and `--test-paste` sends a paste action after a short delay.

## Configuration

Flowz stores user configuration in:

```text
%APPDATA%\Flowz\config.json
```

[`config.example.json`](config.example.json) documents the available settings. The most important fields are:

- `api_key`: provider key stored locally in the user config file.
- `base_url`: OpenAI-compatible API base URL. The default is `https://api.groq.com/openai/v1`.
- `transcription_model`: model sent to `/audio/transcriptions`. The default is `whisper-large-v3`.
- `language`: optional transcription language hint.
- `ffmpeg_path`: FFmpeg executable path.
- `ffmpeg_device`: DirectShow microphone name. Leave blank to use the first detected audio device.
- `low_latency_capture`: keeps a warm FFmpeg capture process ready between dictation sessions.
- `low_latency_preroll_ms`: amount of buffered audio included before the hotkey is fully active.
- `trim_silence`: trims quiet leading and trailing audio before upload.
- `post_process`: enables an additional text cleanup request through `/chat/completions`.
- `post_process_model`: model used for the cleanup pass.
- `paste_result`: pastes the transcript automatically when transcription succeeds.
- `preserve_text_clipboard`: restores the previous text clipboard after paste when possible.
- `visual_indicator`, `audio_ready_sound`, and `tray_icon`: local UI feedback options.
- `ui_theme`: settings window theme.

Environment variables can provide defaults when the config file has no key:

```text
FREEFLOW_API_KEY
GROQ_API_KEY
OPENAI_API_KEY
FREEFLOW_BASE_URL
```

## Packaging

Build a local executable with PyInstaller:

```powershell
.\build-exe.ps1
```

Require FFmpeg to be bundled:

```powershell
.\build-exe.ps1 -RequireBundledFFmpeg
```

Build an installer or fallback package:

```powershell
.\build-installer.ps1 -BuildExe
```

The installer script prefers Inno Setup when `ISCC.exe` is available. If Inno Setup is unavailable, it can fall back to IExpress; if neither packager is available, it creates a ZIP package.

Install the locally built executable for the current Windows user:

```powershell
.\install.ps1 -Build
```

Install and enable Start with Windows:

```powershell
.\install.ps1 -Build -StartWithWindows
```

Uninstall the local per-user installation:

```powershell
.\uninstall.ps1
```

## Privacy and Network Behavior

- API keys are stored locally in the user's Flowz config file.
- Audio is captured locally with FFmpeg.
- Dictation audio is sent to the configured transcription API when a recording is submitted.
- If `post_process` is enabled, the transcript is also sent to the configured chat completions model for cleanup.
- Low-latency capture may keep the microphone active while Flowz is ready for the next dictation.
- Logs are written locally under `%APPDATA%\Flowz`.

Flowz does not include an offline transcription model. Transcription depends on the configured external API unless you point `base_url` at a local OpenAI-compatible service.

## Third-Party Notices

Packaged Windows builds may include FFmpeg for local microphone capture. See [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) for FFmpeg source and license information.

No repository-level license file is currently included.

## Contributing

Report bugs or discuss features in [GitHub Issues](https://github.com/schulxf/flowz/issues). Include your Windows and Python versions, the affected workflow, and relevant logs with credentials removed. Pull requests should keep changes focused and describe how they were verified.
