# Accord changes: Sleep Timer and blurred Now Playing background

## Sleep Timer
- Made the existing Sleep Timer control visible in the full player.
- Added presets for 15, 30, 45, 60, 90, and 120 minutes.
- Added a custom duration option using the existing Material time picker.
- Added a Turn off timer option.
- Updated the playback service to remove any previously scheduled timer callback before scheduling a replacement, preventing an earlier timer from pausing playback after the user changes the duration.

## Blurred artwork background
- The source already contains the `BlendView` artwork background: it loads the current media item's artwork, applies a strong Android `RenderEffect` blur, overlays the artwork for contrast, and crossfades when the track changes.
- That existing behavior is retained rather than duplicating it with another expensive blur layer.

## Build note
The source was updated, and the edited XML resources were parsed successfully. A Gradle build could not be completed in this environment because the Gradle wrapper distribution could not be downloaded (network DNS unavailable). Build locally with `./gradlew assembleDebug` or `gradlew.bat assembleDebug` on Windows.
