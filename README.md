<div align="center">

[🇬🇧 English](README.md) • [🇫🇷 Français](README.fr.md)

# Simple Video Converter (v2.0)

**Copyright © Gaëtan Sencie 2025-2026**
**All rights reserved**

**Free, Offline, Cross-Platform Video Converter Powered by FFmpeg for Windows and Linux**

[![Microsoft Store](https://img.shields.io/badge/Microsoft%20Store-Windows%2010%2F11-0078D6?style=for-the-badge&logo=windows&logoColor=white)](https://apps.microsoft.com/detail/9P990VQJTRTK)
[![Snap Store](https://img.shields.io/badge/Snap%20Store-Linux%20%2F%20Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)](https://snapcraft.io/simple-video-converter)
[![GitHub Releases](https://img.shields.io/badge/GitHub-Releases-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/STENS66/Simple-Video-Converter/releases)

![Free](https://img.shields.io/badge/Price-Free-2ea44f?style=flat-square)
![100% Offline](https://img.shields.io/badge/Processing-100%25%20Offline%20%26%20Local-2ea44f?style=flat-square)
![No Account](https://img.shields.io/badge/Account-None-2ea44f?style=flat-square)
![No Telemetry](https://img.shields.io/badge/Telemetry-None-2ea44f?style=flat-square)
![UI Languages](https://img.shields.io/badge/UI%20Languages-7-blue?style=flat-square)
![FFmpeg](https://img.shields.io/badge/Engine-FFmpeg%20%26%20FFprobe-blue?style=flat-square)
![Hardware Acceleration](https://img.shields.io/badge/Hardware-NVIDIA%20%7C%20AMD%20%7C%20Intel-informational?style=flat-square)
![Security by design](https://img.shields.io/badge/Security-Security%20by%20design-informational?style=flat-square)

</div>

---

## Description

**Simple Video Converter** is a **free**, **high-performance**, **secure**, and cross-platform desktop application designed to simplify the video file conversion process. Leveraging the power of FFmpeg and FFprobe in the background, it provides an efficient solution to convert your videos between various formats, with quality and performance options tailored to your needs.

The application offers full compatibility on **Linux (Ubuntu)** and **Microsoft Windows**, providing great flexibility. It integrates several advanced options, including **hardware detection** and **native support for the AV1 codec (for compatible configurations)**, optimizing performance based on your setup.

It runs **100% offline and locally** on the user's computer, with no account required and no telemetry, offering **enhanced privacy**. Validated and published on the **Microsoft Store** and the **Snap Store**, it provides a robust architecture, a modern interface, and advanced features like **batch processing**.

## Preview

<div align="center">
  <img src="https://github.com/STENS66/Simple-Video-Converter/blob/main/images/window.png?raw=true" alt="Screenshot of Simple Video Converter (Light mode)" width="800">
  <br><br>
  <img src="https://github.com/STENS66/Simple-Video-Converter/blob/main/images/darkmode.png?raw=true" alt="Screenshot of Simple Video Converter (Dark mode)" width="800">
  <br><br>
  <img src="https://github.com/STENS66/Simple-Video-Converter/blob/main/images/neonmode.png?raw=true" alt="Screenshot of Simple Video Converter (Neon mode)" width="800">
</div>

## Compatibility

Desktop application designed for:

- **Windows:** 10 and 11 (64-bit).
- **Linux:** Available via **Snap** package on Ubuntu and compatible distributions.

## Features

**Simple Video Converter** offers a clear user interface and robust features for a complete video conversion experience.

**Interface Language Selection:**
- Choose between **French**, **English**, **German**, **Spanish**, **Portuguese (Brazil)**, **Italian**, and **Japanese** via the "Languages" tab in the menu bar.

**Flexible File Adding:**
- Easily drag and drop your video files directly into the dedicated area.
- Manually select one or multiple files via a user-friendly dialog box.

**Conversion List Management:**
- View all added files in a detailed table displaying name, duration, size, and status.
- **Advanced List Ergonomics:** Full support for `Ctrl + Click` and `Shift + Click` for multi-selection.
- **Instant Repositioning:** Move multiple selected files directly to the top or bottom of the queue in one click.
- **Visual Drag & Drop:** Fluidly reorder files manually using the mouse.
- **Delta Storage Insights:** A dedicated "Output / Gain" column showing storage space saved or lost in Megabytes (MB) and Percentages (%) immediately after processing.
- **Multi-stream & Batch Control:** `Right-click` to manage multiple audio tracks and subtitles, or quickly toggle specific languages and codecs for the entire queue.
- Reorder files in the list for precise sequential processing.
- Remove unwanted files from the list before conversion.
- **In-Line Technical Details, Smart Bitrate Estimation & HTML Reports:** Instantly view key stream tags (e.g., `[1920x1080, 5000 kbps]`) directly in the selection dialog, or open a rich, scrollable HTML information report for large MKV files. Features a 4-stage bitrate detection engine that automatically calculates and flags mathematical estimates (e.g., `~3480 kbps (estimated)`) when native stream metadata is missing.

**Customizable Output Options:**
- **Output Directory & Quick Access:** Easily choose the folder where your converted videos will be saved, and open it at any time in your native system file explorer with a single click via the dedicated quick-open folder button.
- **Output Formats:** Convert your videos to popular formats such as MKV, MP4, AVI, and WebM.
- **Smart "Keep Original Format" Mode:** Process heterogeneous batch queues (e.g., a mix of `.mp4`, `.mkv`, `.webm`, and `.avi`) in a single pass while dynamically retaining each source file's native extension. Includes on-the-fly per-file codec validation, silent subtitle fallback (`mov_text` / `webvtt`), and fail-fast 2-pass pre-validation to prevent wasted CPU cycles.

**Advanced Video Control & Hardware:**
- **Target Size with 2-pass Encoding:** Set the desired final size for your video (adjustable limit from 1 to 50,000 MB).
  - **Advantages:** Ideal for adhering to strict size limits when sharing on platforms like Discord, social media, or via email, while aiming for the best possible visual quality for that size.
  - **Accuracy & Technology:** The system utilizes FFmpeg's 2-pass encoding mode. You can expect an accuracy of 92% to 98% relative to the requested target (e.g., for a 100 MB request, the final file will generally be between 92 and 98 MB). This safety margin aims to stay below the set limit, accounting for the dynamic constraints of the scenes, container, and audio (on a very short clip, or depending on the audio and container size, the final file size may still slightly exceed the target).
- **Universal "Copy" Mode (Passthrough) with Smart UI Lock:** Ability to instantly remux or extract audio and subtitle streams without re-encoding the video track. Automatically locks and grays out resolution scaling options when active (preventing filter conflicts) and restores your previous resolution settings when switching back to an encoder.
- **Advanced Hardware Detection:** The application automatically identifies available hardware (NVIDIA GPU, AMD, Intel) and adapts encoding options accordingly.
- **Video Codecs:** Extensive support including H.264, HEVC, VP9, Xvid, and **AV1** (for compatible hardware).
- **Dynamic Codec Management:** Smart detection of available codecs based on the FFmpeg version (embedded or GPL), backed by compatibility rules aligned with modern ISO/FFmpeg standards (such as native Opus in MP4, and VP9/Vorbis in MKV).
- **Video Quality:** Adjust quality with the Constant Rate Factor (CRF) or define a specific bitrate.
- **Encoding Presets:** Apply presets (ultrafast, medium, veryslow, etc.) to balance speed and file size.
- **Resolution:** Resize your videos (1080p, 720p, etc.) or define a custom resolution.
- **Smart Aspect Ratio Protection:** Automatically calculates the correct dimensions when resizing to prevent video stretching. Uses a Modulo 2 truncation engine to achieve even-numbered resolutions and reduce the risk of hardware encoder crashes.

**Audio Options:**
- **Audio Codecs:** Select the desired codec (AAC, MP3, Opus, Vorbis) or copy the original stream.
- **Audio Bitrate:** Define a specific bitrate to control sound quality.

**File Conflict Management:**
- Choose automatic action: ask, overwrite, skip, or rename the new file.
- **Strict Anti-Overwrite Protection:** Automatically neutralizes the global "Overwrite" rule and forces a `_converted` suffix if the output path collides with the exact source file path (using case-insensitive absolute path matching), to prevent accidental overwriting of original files (excluding hardware failure, system errors, or power loss).

**Automation and Convenience:**
- **Automated Power Management:** Set your PC to Sleep, Hibernate, or Shut down after completing a long queue. Includes a **60-second cancelable safety countdown** and smart session resets to prevent accidental shutdowns.
- **Settings Persistence:** Your preferences (sliders, positions, themes) are saved and restored between sessions.
- Option to delete original files after success.
- Option to open the output folder upon completion.

**Real-Time Monitoring:**
- Progress bar and real-time status updates.
- **Intelligent Global ETA:** Remaining time calculation based on file weight (processed bytes) rather than simple file count, generally offering a more stable estimate.
- **Post-Batch Session Report:** Summary of average bitrate, speed factors, total time spent, and total space recovered printed inside the event log window.
- **Enhanced Log Management:** Built-in event log for better tracking of operations and debugging.

### Enhanced User Experience

- **Smart Settings:** To avoid errors, the application offers pre-configured settings and value ranges adapted to each codec.
- **Visual Themes:** Customize your experience with 4 themes: **Light** (default), **Dark**, **Neon**, and **Cyberpunk**.
- **Intuitive Guidance:** Explanatory tooltips on every option.
- **Smart Window Restoration & Dialog Centering:** Automatically restores the main window's exact prior state (windowed or maximized) before displaying completion popups if minimized to the taskbar, while keeping automated post-queue actions (like Shutdown) completely silent.
- **Clean Error Reporting:** User-friendly, localized error dialogs that separate clear explanations from raw system exceptions (neatly tucked inside a collapsible "Details" panel) and eliminate raw HTML character entities on complex file paths.

## Licenses and FFmpeg Codecs

Licensing and bundled FFmpeg binaries differ depending on the operating system:

- **Windows:** to facilitate distribution on the Microsoft Store, the Windows version bundles an **LGPL** build of FFmpeg that does not include certain **GPL**-licensed codecs (such as H.264 or HEVC) by default. The application detects missing codecs and lets you manually configure an external GPL build.
- **Linux (Snap):** the Snap package is self-contained and bundles pre-compiled FFmpeg binaries under the **GPL v3** license (versions 8.1 and 7.1), supporting these codecs without additional setup.

### On Windows

1. Download an FFmpeg version including GPL codecs (e.g., "ffmpeg-7.1.1-essentials_build" or "full_build"). We recommend [gyan.dev](https://www.gyan.dev/ffmpeg/builds/).
2. Unzip the archive.
3. In the application, go to `Configuration > Configure FFmpeg/FFprobe paths...`.
4. Point to the location of your `ffmpeg.exe` and `ffprobe.exe` files.
5. Restart the application.

### On Linux (Ubuntu/Snap)

**Plug & Play Experience:** The Linux version (Snap) is a **strictly confined**, all-in-one package. Unlike the Windows version, configuration is fully automatic: the "Configuration" menu for selecting FFmpeg paths is disabled as the application manages the conversion engine internally.

**Intelligent Adaptive Engine:** The Linux (Snap) version features an adaptive detection system. It includes two distinct conversion engines:

- **Engine 8.1 (High Performance):** Used for recent hardware and the latest drivers.
- **Engine 7.1 (Maximum Compatibility):** Used as an automatic fallback to help maintain NVIDIA hardware acceleration compatibility, even on older configurations.

The application analyzes your system at startup and selects the most suitable engine without any intervention on your part.

**Open Source Compliance (FFmpeg):** This application includes pre-compiled FFmpeg binaries (Versions 8.1 and 7.1).

- **License:** These binaries are distributed under the GNU General Public License (GPL) version 3.
- **Source Code:** The source code and compilation scripts are available on the BtbN/FFmpeg-Builds repository or on the official ffmpeg.org website. Simple Video Converter acts as a proprietary graphical interface for these tools.

⚠️ **Note on External Drives (USB/SD):** Because the application runs in a secure sandbox ("Strict confinement"), it cannot access your external drives by default. If your videos are stored on a USB stick or a secondary hard drive, you must grant permission by running this command once in your terminal:

```bash
sudo snap connect simple-video-converter:removable-media
```

⚠️ **Note on Power Management:** Because of strict confinement, to allow the application to automatically shut down your Linux PC after a conversion queue, you must grant the permission by running this command once in your terminal:

```bash
sudo snap connect simple-video-converter:shutdown
```

## Target Audience

This program is intended for a wide audience, from casual users to content creators on **Windows and Linux**. It is ideal for those looking for a quick solution to adapt their video files without complex settings. Support for hardware acceleration and the **AV1** codec makes it particularly performant on modern systems.

## 🔒 Security & Privacy

Simple Video Converter follows a privacy-focused approach (**Security by design**) aimed at minimizing file exposure during conversions:

- **100% offline, local architecture with no telemetry:** Video processing is designed to run locally, with no account required, no telemetry, and no cloud dependency. The application does not require an internet connection for its conversion functionality. See the [Privacy Policy](https://github.com/STENS66/Simple-Video-Converter/blob/main/Privacy-Policy-Simple-Video-Converter.md).
- **Local data processing:** Your videos remain on your local storage and are not sent to remote servers.
- **Software independence:** The application operates autonomously with local FFmpeg and FFprobe binaries, without relying on third-party online services.

## Download

- [Microsoft Store (Windows 10/11)](https://apps.microsoft.com/detail/9P990VQJTRTK)
- [![Get it from the Snap Store](https://snapcraft.io/static/images/badges/en/snap-store-black.svg)](https://snapcraft.io/simple-video-converter)
- Or install via terminal:

```bash
sudo snap install simple-video-converter
```

- [GitHub Releases](https://github.com/STENS66/Simple-Video-Converter/releases)

## License & Privacy Policy

- **Price & license:** Simple Video Converter is **free to use** and distributed as proprietary software (*All rights reserved*; see the [Licenses and FFmpeg Codecs](#licenses-and-ffmpeg-codecs) section regarding third-party binaries). Redistribution or modification requires permission from the author.
- **Privacy Policy:** [Privacy-Policy-Simple-Video-Converter.md](https://github.com/STENS66/Simple-Video-Converter/blob/main/Privacy-Policy-Simple-Video-Converter.md)

## Contact

- Bug reports & feedback: Open an issue on [GitHub Issues](https://github.com/STENS66/Simple-Video-Converter/issues) or reach out by email.
- Email: app.sencie@gmail.com
- LinkedIn: [Gaëtan Sencie](https://www.linkedin.com/in/ga%C3%ABtan-sencie-applications-python)
- GitHub: [STENS66](https://github.com/STENS66)

## About the Developer

**STENS66 | Simple, Private & Offline Software**

Developed by **Gaëtan Sencie**, an independent and self-taught software developer based in Belgium.

STENS66 focuses on creating practical, privacy-conscious desktop applications for Windows and Linux. The development philosophy emphasizes simplicity, local processing, and user independence, without unnecessary complexity or mandatory cloud services.

Officially distributed on the **Microsoft Store**, **GitHub**, and the **Snap Store**. Discover more projects on [GitHub](https://github.com/STENS66).

Thank you for using **Simple Video Converter**.
