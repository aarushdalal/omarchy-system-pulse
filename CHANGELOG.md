# Changelog

## [1.3.0] - 2026-12-14

- **Sonora & Spotify MPRIS Priority Fallback**: Updated `cards/AudioCard.qml` and `services/MediaTrackingService.qml` so when all media players are paused, selection prioritizes `Sonora` before `Spotify` before other non-dummy MPRIS players (while still preferring actively playing or uncorked audio streams first).
- **Audiophile DSP Telemetry & Vector Icons**: Added audiophile DSP preset/sink/bitrate telemetry pills in `AudioCard.qml`, measurement coverage telemetry across `ComputeCard.qml`, `FanCard.qml`, `StorageCard.qml`, and `WeatherCard.qml`, and bundled vector `system-pulse` SVG icons.
- **Native 48 kHz Spectrum Sampling & Glass Polish**: Updated `services/audio-spectrum.c` to native 48 kHz / 800-sample frames (60 FPS without resampling), removed duplicate cloud sync bar indicators from `BarWidget.qml`, and standardized `RefinedKeyboardPanel.qml` / `RefinedPopupCard.qml` to the universal 68% black glass backdrop.

## [1.2.0] - 2026-11-02

- Add accessible compact tabs and bounded directional page reveals with reduced-motion/closed-state guards.
- Add short-screen scrolling and keyboard access; preserve six sections, live collectors and truthful storage states.
- Use restrained glass and retain click-open dashboards until explicit dismissal. Add real Qt interaction/layout regression checks.

## [1.1.1] - 2026-11-01

- Replace unsupported storage grades and hard-coded SMART health, endurance, TRIM, model and link claims with explicit measurement coverage.
- Keep missing capacity and temperature distinct from measured zero; show loading, available, partial, stale, unsupported, unavailable and collector-error states.
- Reject malformed output and plausible JSON from failed collector processes; label retained previous values and recover on fresh samples.
- Add synthetic state, process-error/recovery, capacity and storage-card rendering checks. No privileged SMART probing or new service is introduced.

## [1.1.0] - 2026-10-11

- Preset-aware dashboard, event-driven focus/sync updates, inactive collector pause, unavailable weather/SMART placeholders and clearly labelled fan curve model.
- Clean current release files and retire workstation captures. Existing public history is preserved. Future commits use a GitHub noreply address; CI checks current release payloads.
- See docs/RELEASE-PRIVACY.md for scope and limitations. Sample artwork illustrates the design, rather than proving a live runtime result.

All notable changes to `omarchy-system-pulse` will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.4] - 2026-09-29

### Fixed
- Fixed issue where album poster/artwork disappeared during audio playback and only appeared upon pause.
- Removed faulty browser-player title matching guard in `services/MediaTrackingService.qml` that suppressed `artUrl` during active audio playback.
- Added comprehensive metadata fallback (`mpris:artUrl` and YouTube thumbnail resolution) in `services/MediaTrackingService.qml` and `cards/AudioCard.qml`.
- Fixed component reference in `BarWidget.qml` to `SystemPulseDashboard`.
- Added automated regression test suite in `tests/test_media_artwork.py`.

## [1.0.3] - 2026-09-22

### Security
- Hardened `services/weather-fetcher.sh` with a strict byte limit (2048 bytes) enforced at the network ingestion boundary before buffering, terminating oversized streams via SIGPIPE to prevent memory exhaustion.
- Replaced manual JSON string interpolation in `services/weather-fetcher.sh` with robust RFC 8259 serialization via `jq`, ensuring safe handling of quotes, backslashes, newlines, control characters, and Unicode.
- Eliminated vulnerable `echo | xargs` calls in `services/weather-fetcher.sh` to prevent script crashes on unmatched quotes and backslashes.
- Secured weather cache file writes using unpredictable `mktemp` temporary files with `0600` permissions and atomic replacement.
- Enforced `textFormat: Text.PlainText` across all weather-derived text sinks in `cards/WeatherCard.qml` to prevent rich-text and markup injection.
- Added defense-in-depth `textFormat: Text.PlainText` and environment isolation for media sinks in `cards/AudioCard.qml` and `BarWidget.qml`.
- Added comprehensive end-to-end security regression test suite in `tests/test_weather_security.py`.

## [1.0.2] - 2026-09-13

### Added
- Native PipeWire stream tracking and browser media reconciliation (`services/MediaTrackingService.qml`).
- Active window toplevel title reconciliation with Wayland for Chromium/Brave browsers to resolve multi-tab media desynchronization.
- Dedicated hardware volume sink tracking and mouse wheel track navigation.

### Security
- Replaced shell string interpolation and redirection in `services/FanService.qml` with a native file-descriptor based atomic no-follow store helper (`services/fan-config-store.c` and `services/fan-config-store.py`).
- Enforced validated private directory creation (`mode 0700`, owner verification) preventing symlink pre-creation and arbitrary file overwrite vulnerabilities.
- Configured all child helper processes (`FanService`, `HardwareStats`, `WeatherCard`, `AudioVisualizerService`, `ComputeCard`) to execute via trusted fixed paths with minimal explicit environments (`clearEnvironment: true`), eliminating ambient PATH manipulation.
- Hardened `weather-fetcher.sh` and `stats-collector.sh` with explicit isolated PATH, trusted binary execution, and safe user-private atomic cache storage.

## [1.0.0] - 2026-09-08

### Added
- Initial clean public release for Omarchy 4.0.2 / Arch Linux.
- Center bar widget with hardware telemetry (CPU, RAM, storage, battery, fans).
- Audio controls with MPRIS media integration and optional PipeWire spectrum visualizer.
- Graceful fallback detection when specific sensors or external tools are unavailable.
- Comprehensive safe user installer script (`install.sh`) supporting `--dry-run`.
- Full security exclusions, sanitized configurations, and complete documentation.
