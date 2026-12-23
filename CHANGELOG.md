# Changelog

All notable NativeForge changes will be documented in this file.

The project is currently under development.

## Unreleased

### Added
- Added the NativeForge spoofing and integrity control interface in Android Settings.
- Added a global spoofing master switch.
- Added an option to disable the secure-window flag, allowing screenshots and screen recording in apps that otherwise block them.
- Added per-target PIF controls for Google Play Services, Google Play Store, and Google Photos.
- Added custom security-patch configuration.
- Added built-in PIF device selection, custom PIF import from JSON or PROP files, and an option to clear the imported profile.
- Added Keybox management, including enabling or disabling Keybox use, applying it globally or to selected target apps, downloading available Keybox files, importing a custom `.xml` file, and clearing the custom Keybox.
- Added app and game spoofing with per-app device profile assignment.
- Added custom device profile creation, editing, selection, and removal.
- Added HMA (Hide My Apps) controls, including hiding custom/root-related apps, managing hidden-app blacklist and whitelist entries, per-caller custom visibility rules, and HMA rule management.
- Added an action to force-stop configured spoofed applications so changes can be applied immediately.
- Added remote configuration for the Canary Miner device-list endpoint and KeyboxHub verification-file endpoint, allowing endpoint changes without rebuilding the APK.
- Added persistent fallback storage for remote endpoint values so previously retrieved configuration can remain available when a remote-config request fails.
- Added Canary Miner source selection for device and beta profile lists.
- Added background loading for Canary Miner remote configuration and device lists to avoid performing network requests on the main thread.
- Added a 23-minute cache for the Canary Miner endpoint configuration and fetched device lists, reducing repeated GitHub API requests.
- Added per-source device-list caching so different Canary Miner list paths are cached independently.

### Improved
- Reused cached Canary Miner configuration and device lists while their 23-minute cache window is valid.
- Preserved the last successfully saved remote endpoint values as a fallback when refreshing remote configuration fails.
- Kept device-list retrieval separate from profile-content downloads; selected profile content is fetched using the download URL supplied by the device-list response.

### Notes
- The 23-minute cache applies to the Canary Miner endpoint configuration and device lists. It does not describe a 23-minute cache for downloaded PIF profile contents or KeyboxHub responses.
- Remote configuration is hosted in `config/remote-config.json`. The current configuration provides the KeyboxHub verification API endpoint and the Canary Miner contents API base URL.
- This changelog records the current feature set represented by the NativeForge Settings sources and the latest supplied Smali archive. Compatibility and runtime behavior may vary by Android version and ROM implementation.
