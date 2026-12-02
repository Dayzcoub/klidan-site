# KLIDAN

A modular desktop multimedia platform for live performance, stage production, events and creative projects. Shared audio, video and media infrastructure supports specialized workspaces. Games are one application, not the platform's sole purpose.

Модульная мультимедийная платформа для сцены, выступлений, мероприятий и творческих проектов. Общее ядро звука, видео и медиатеки служит основой специализированных рабочих пространств.

Reviewed: 2026-12-02. Scope: public Beta 0.1.18.

## Distribution

Free distribution including commercial events; not a claim that all third-party content or codecs are royalty-free. FFmpeg corresponding sources and licensing notices are available with the release.

## Available features

- **Audio engine and mixer** (available_beta): Native AudioHost; Program, Video, Voice and MASTER mixing and metering; selected audio devices and Program/Preview routing. Limits: Actual latency and device compatibility depend on hardware and configuration.
- **Microphone processing and VST3** (available_beta): Live microphone input, gain, HPF, gate, compressor and compatible VST3 audio effects in the voice path. Limits: Not a general-purpose DAW or unrestricted VST3 instrument/effect host.
- **A/B video mixer** (available_beta): Two decks, preview, transitions, Quick Media, supported video files, images and camera sources.
- **Video preparation** (available_beta): Inspect incompatible media and offer preparation before playback; queue, cancel and reuse validated prepared files. Limits: Source files are preserved. Not a standalone manual video converter.
- **Audio media library and editor** (available_beta): Import audio, search tracks, edit playback markers and reusable fragments without modifying original audio.
- **Separate audience display** (available_beta): Operator interface and separate Full HD 1920 × 1080, 16:9 Program output; direct display/HDMI and NDI High Bandwidth video. Limits: NDI audio is not released in this beta.
- **Local operation** (available_beta): Core workflows use local media and equipment; no mandatory cloud service for these workflows.

## Modules

- **Audio and video production tools** (production, available_beta): Shared audio mixer, microphone processing, media library, video mixer and Program output.
- **Continue the Song / Продолжи песню** (game, available_beta): Team music game with categories, prepared fragments, timer, scoring, audience display and session recovery.
- **Randomizer** (utility, in_development): Draw numbers, names and prizes, maintain draw results and present animated templates. Not yet a completed public module.
- **Stopwatch** (utility, in_development): Standalone stopwatch with audience presentation; not the existing game's internal timer.
- **Countdown** (utility, planned): Standalone countdown for events and stage presentation.
- **Vocal workspace** (production, concept): A dedicated single-window workflow for microphone settings, effects, backing-track playback and second-screen video.
- **Show Control** (production, concept): Cue-based sound and video playback, transitions, delays and scripted sequences.

## Status definitions

- available_beta: Available in the specified public test release; not a stability guarantee.
- in_development: Development or qualification in progress; not available as a completed module in the specified public beta.
- planned: Roadmap item; not available in the specified public beta; no promised release date.
- concept: Potential product direction; not a delivered feature or committed release.

## Compatibility

- Windows 10/11 x64. macOS: planned. Linux: not_announced.
Published minimum hardware specifications are not established here. Test actual audio/video hardware before live use. NDI requires a compatible runtime and network. VST3 support is limited to compatible audio effects in the voice path.

## Roadmap

- ndi_audio (planned): NDI audio transport.
- spout (planned): Spout output and later overlay workflows.
- portable_data (planned): Import/export of prepared games, media library and portable settings.
- media_library_expansion (in_development): Further media library architecture and workflows; not part of this public beta.
- localization (in_development): Further localization; do not infer full multilingual support from partial work.
- macos (planned): Future macOS support; no public macOS build.
- remote_integrations (planned): Remote control and external show-system integration, including OSC and MIDI; no released general-purpose control API.
- public_sdk (planned): Possible public module SDK after internal architecture is established; no current public SDK.

## Beta limitations

This is a test release. Stability and hardware compatibility are not guaranteed. Crashes and data loss are possible. Keep an independent, verified backup. Do not rely on beta as the sole critical tool or sole copy of important content at an event. Review release notes before installing. The installer uses a self-signed certificate without public CA trust.

## Release and download

Version-specific snapshot; for newer releases consult the official signed update feed and release list. Do not bypass installer or update security checks.
- [Release notes](https://github.com/Dayzcoub/klidan-site/releases/tag/beta-v0.1.18): Read before installation.
- [Installer](https://github.com/Dayzcoub/klidan-site/releases/download/beta-v0.1.18/KLIDAN-0.1.18-Setup.exe): 87674000 bytes; SHA-256 aa534d95826af002e355f4e38124be8df3dfdb90d8cb695439fcd45884cb709e.
- [FFmpeg sources](https://github.com/Dayzcoub/klidan-site/releases/download/beta-v0.1.18/KLIDAN-FFmpeg-Corresponding-Source-VM-PREP-6E-custom.zip): Corresponding source archive.
- [Signed beta manifest](https://klidan.dayzcoub.com/updates/beta.json): JSON envelope containing base64 payload and signature; use the application verification mechanism for trusted updates.

## Actual screenshots

- [video-mixer](https://klidan.dayzcoub.com/assets/screenshots/video-mixer.png): Actual beta screenshot.
- [audio-mixer](https://klidan.dayzcoub.com/assets/screenshots/audio-mixer.png): Actual beta screenshot.
- [media-library](https://klidan.dayzcoub.com/assets/screenshots/media-library.png): Actual beta screenshot.
- [game-quick-start](https://klidan.dayzcoub.com/assets/screenshots/game-quick-start.png): Actual beta screenshot.
- [game-host-console](https://klidan.dayzcoub.com/assets/screenshots/game-host-console.png): Actual beta screenshot.
- [game-song-selection](https://klidan.dayzcoub.com/assets/screenshots/game-song-selection.png): Actual beta screenshot.
- [game-playback](https://klidan.dayzcoub.com/assets/screenshots/game-playback.png): Actual beta screenshot.

## Agent resources

- [Product catalog](https://klidan.dayzcoub.com/api/v1/product.json): Canonical JSON: all product facts, availability, compatibility and limitations.
- [Features](https://klidan.dayzcoub.com/api/v1/features.json): Current public beta capabilities and limitations.
- [Modules](https://klidan.dayzcoub.com/api/v1/modules.json): Specialized workspaces and status.
- [Compatibility](https://klidan.dayzcoub.com/api/v1/compatibility.json): Operating systems and hardware qualification limits.
- [Releases](https://klidan.dayzcoub.com/api/v1/releases.json): Version-specific installer metadata and pointers to live release sources.
- [OpenAPI](https://klidan.dayzcoub.com/api/openapi.json): Read-only static JSON resource descriptions.
- [Official signed beta update manifest](https://klidan.dayzcoub.com/updates/beta.json): Existing application update feed.

Public product information only. No remote control, install or execute endpoints. This catalog is not a guarantee of discoverability or recommendation by any AI service.
