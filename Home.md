<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>YouTube Auto Pause Pro Wiki</span></h1><p><strong><span>Version:</span></strong><span> 2.3.0</span><br><strong><span>Latest documented release:</span></strong><span> October 24, 2026</span></p><h2><span>1. Overview</span></h2><p><span>YouTube Auto Pause Pro is a Chrome extension that automatically pauses YouTube videos when the user switches tabs or browser windows. It uses a background service worker to track tab and window focus and a content script to manage video playback.</span></p><p><span>The extension includes controls for enabling or disabling auto-pause, optional Picture-in-Picture (PiP) blocking, and a per-tab auto-pause setting introduced in version 2.3.0.</span></p><p><span>The project uses Chrome Extension Manifest V3 and supports YouTube's single-page application navigation.</span></p><h2><span>2. Features</span></h2><h3><span>Automatic Playback Control</span></h3><ul><li><p><span>Detects browser tab activation and window focus changes.</span></p></li><li><p><span>Communicates focus-state changes to open YouTube tabs.</span></p></li><li><p><span>Provides an enable/disable control through the extension popup.</span></p></li><li><p><span>Protects manually initiated pauses from unintended automatic playback changes.</span></p></li></ul><h3><span>Per-Tab Auto-Pause Control</span></h3><p><span>Introduced in version 2.3.0, the </span><strong><span>Auto-Pause for This Tab</span></strong><span> toggle allows users to control auto-pause independently for each YouTube tab.</span></p><ul><li><p><span>When disabled for a tab, the video continues playing normally in the background during tab or window switches.</span></p></li><li><p><span>Each tab's setting is preserved while the tab remains open, including across page refreshes and YouTube single-page application (SPA) navigation.</span></p></li><li><p><span>Tab-scoped storage is automatically cleaned up when the corresponding tab closes.</span></p></li><li><p><span>Manual pause protection remains in effect across per-tab state transitions.</span></p></li><li><p><span>On non-YouTube pages, the popup disables the tab-specific toggle and displays an indicator.</span></p></li></ul><h3><span>Picture-in-Picture Control</span></h3><p><span>Version 1.2.0 introduced an optional PiP-blocking feature.</span></p><p><span>When enabled, the extension attempts to prevent PiP use while the viewing context is inactive. This includes exiting an active PiP session, setting the video's </span><code><span>disablePictureInPicture</span></code><span> attribute, and monitoring </span><code><span>enterpictureinpicture</span></code><span> events. PiP permission is restored when the viewing context becomes active again.</span></p><h3><span>Dynamic Video Detection</span></h3><p><span>The extension uses a </span><code><span>MutationObserver</span></code><span> to detect video elements that YouTube dynamically creates or replaces. This supports changes to YouTube's page content without relying solely on the initial page load.</span></p><h3><span>YouTube Navigation Support</span></h3><p><span>The extension handles the following navigation events:</span></p><ul><li><p><code><span>yt-navigate-finish</span></code></p></li><li><p><code><span>spadated</span></code></p></li><li><p><code><span>popstate</span></code></p></li></ul><p><span>These events help maintain functionality when navigating between videos or using browser history without a complete page reload.</span></p><h3><span>Popup Status Information</span></h3><p><span>The popup displays live information about video playback and extension status. The documented status information includes the number of playing videos, the total number of detected videos, and whether the extension is enabled.</span></p><h2><span>3. Installation</span></h2><p><span>The changelog does not contain a complete installation procedure. It records that version 1.3.0 added a </span><code><span>README.md</span></code><span> containing installation, configuration, usage, and troubleshooting documentation.</span></p><p><span>Refer to the project's </span><a href="https://github.com/Fraded-Panda-25/youtube-auto-pause-pro/blob/main/README.md"><span>README.md</span></a><span> for installation instructions.</span></p><p><span>The changelog confirms that the extension uses Manifest V3 and that its content script is injected into pages matching </span><code><span>*.youtube.com/*</span></code><span>.</span></p><h2><span>4. Usage and Configuration</span></h2><h3><span>Automatic Pause Control</span></h3><p><span>Use the extension popup to enable or disable automatic pause behavior.</span></p><p><span>When auto-pause is disabled for an individual tab, that tab continues playback normally during tab or window switches, as documented in version 2.3.0.</span></p><h3><span>Per-Tab Configuration</span></h3><p><span>Use the </span><strong><span>Auto-Pause for This Tab</span></strong><span> toggle in the popup, located directly below the Picture-in-Picture control.</span></p><p><span>The setting applies independently to the selected YouTube tab and persists while that tab remains open, including across refreshes and SPA navigation.</span></p><h3><span>Picture-in-Picture</span></h3><p><span>Use the PiP toggle in the popup to control whether the extension attempts to block Picture-in-Picture when the viewing context becomes inactive.</span></p><h3><span>Video Status</span></h3><p><span>The popup's status information helps identify detected videos, currently playing videos, and the extension's enabled state.</span></p><p><span>For detailed operational instructions, consult the project README.</span></p><h2><span>5. Technical Architecture</span></h2><p><span>The changelog identifies the following components and mechanisms:</span></p>
Component | Responsibility
-- | --
manifest.json | Declares the extension configuration and permissions.
background.js | Tracks tab and window focus changes and coordinates focus-state updates.
content.js | Handles video playback control, manual pause protection, navigation events, and PiP behavior.
popup.html | Defines the popup interface and control layout.
popup.js | Manages popup controls, settings, and status communication.
popup.css | Styles the popup interface.

<p><span>The extension uses </span><code><span>chrome.storage.local</span></code><span> for persistent settings and </span><code><span>chrome.storage.onChanged</span></code><span> to synchronize changes. The background service worker also listens for </span><code><span>chrome.tabs.onRemoved</span></code><span> to clean up tab-specific storage.</span></p><p><span>Additional safeguards documented in earlier releases include duplicate-action prevention and handling of rejected </span><code><span>video.play()</span></code><span> promises.</span></p><h2><span>6. Changelog Summary</span></h2><h3><span>Version 2.3.0 — October 24, 2026</span></h3><ul><li><p><span>Added the per-tab </span><strong><span>Auto-Pause for This Tab</span></strong><span> toggle.</span></p></li><li><p><span>Enabled independent auto-pause control for each YouTube tab.</span></p></li><li><p><span>Preserved per-tab settings across refreshes and SPA navigation while the tab remains open.</span></p></li><li><p><span>Added automatic cleanup of tab-scoped storage when a tab closes.</span></p></li><li><p><span>Maintained manual pause protection across per-tab state transitions.</span></p></li><li><p><span>Added a disabled-state indicator for the tab toggle on non-YouTube pages.</span></p></li></ul><h3><span>Version 1.3.0 — August 22, 2026</span></h3><ul><li><p><span>Added the Apache License 2.0 license file.</span></p></li><li><p><span>Added </span><code><span>AGENTS.md</span></code><span> for AI coding-agent development guidelines.</span></p></li><li><p><span>Added </span><code><span>PROMPT.md</span></code><span> for project requirements and technical specifications.</span></p></li><li><p><span>Added </span><code><span>README.md</span></code><span> for installation, configuration, usage, troubleshooting, and contribution guidance.</span></p></li></ul><h3><span>Version 1.2.0 — August 20, 2026</span></h3><ul><li><p><span>Added optional Picture-in-Picture blocking.</span></p></li><li><p><span>Added a PiP toggle and status display to the popup.</span></p></li><li><p><span>Initialized storage-backed settings during installation.</span></p></li></ul><h3><span>Version 1.1.0 — August 19, 2026</span></h3><ul><li><p><span>Added a background service worker for tab and window focus tracking.</span></p></li><li><p><span>Added YouTube SPA navigation support and dynamic video detection.</span></p></li><li><p><span>Improved manual pause protection, duplicate-event handling, and playback promise handling.</span></p></li><li><p><span>Added live popup statistics and storage-backed settings.</span></p></li><li><p><span>Reworked the content script and popup communication.</span></p></li></ul><h3><span>Version 1.0.0 — April 6, 2026</span></h3><ul><li><p><span>Initial release with basic auto-pause on tab switches.</span></p></li><li><p><span>Added a popup enable/disable toggle.</span></p></li><li><p><span>Established Manifest V3 compliance and YouTube content-script injection.</span></p></li></ul><p><span>The published changelog does not list release entries between versions 1.3.0 and 2.3.0.</span></p><h2><span>7. Known Limitations</span></h2><p><span>The changelog documents the following limitations:</span></p><ol start="1"><li><p><strong><span>Browser autoplay policies:</span></strong><span> The extension cannot override browser-level policies. If the browser blocks </span><code><span>video.play()</span></code><span>, automatic playback restoration may fail.</span></p></li><li><p><strong><span>YouTube interface changes:</span></strong><span> The extension depends on YouTube's DOM structure. Major interface changes may temporarily affect video detection.</span></p></li><li><p><strong><span>Picture-in-Picture compatibility:</span></strong><span> PiP blocking depends on the </span><code><span>disablePictureInPicture</span></code><span> property, which may not be supported by every Chromium-based browser.</span></p></li><li><p><strong><span>Rapid focus changes:</span></strong><span> Switching focus rapidly across multiple tabs may cause brief audio overlap before playback states are reconciled.</span></p></li></ol><h2><span>8. Contributing</span></h2><p><span>The changelog records the addition of development documentation in version 1.3.0:</span></p><ul><li><p><code><a href="https://github.com/Fraded-Panda-25/youtube-auto-pause-pro/blob/main/AGENTS.md"><span>AGENTS.md</span></a></code><span>: Development guidelines and coding standards for AI coding agents.</span></p></li><li><p><code><a href="https://github.com/Fraded-Panda-25/youtube-auto-pause-pro/blob/main/PROMPT.md"><span>PROMPT.md</span></a></code><span>: Project requirements and technical specifications.</span></p></li><li><p><code><a href="https://github.com/Fraded-Panda-25/youtube-auto-pause-pro/blob/main/README.md"><span>README.md</span></a></code><span>: Documentation that includes contribution guidance.</span></p></li></ul><p><span>Review the relevant project documentation before making changes. The changelog does not specify a required branch strategy, test command, or pull-request procedure.</span></p><h2><span>9. License</span></h2><p><span>The project identifies </span><strong><span>Apache License 2.0</span></strong><span> as its license. The </span><code><span>LICENSE</span></code><span> file was added in version 1.3.0.</span></p><p><span>Refer to the repository's </span><a href="https://github.com/Fraded-Panda-25/youtube-auto-pause-pro/blob/main/LICENSE"><span>LICENSE file</span></a><span> for the complete license terms.</span></p><h2><span>10. Project Links</span></h2><ul><li><p><a href="https://github.com/Fraded-Panda-25/youtube-auto-pause-pro"><span>GitHub Repository</span></a></p></li><li><p><a href="https://github.com/Fraded-Panda-25/youtube-auto-pause-pro/blob/main/README.md"><span>README and Documentation</span></a></p></li><li><p><a href="https://github.com/Fraded-Panda-25/youtube-auto-pause-pro/blob/main/CHANGELOG.md"><span>Full Changelog</span></a></p></li><li><p><a href="https://github.com/Fraded-Panda-25/youtube-auto-pause-pro/blob/main/LICENSE"><span>License</span></a></p></li></ul><div><hr></div><p><strong><span>Documentation scope:</span></strong><span> This wiki summarizes the repository changelog. Where the changelog does not provide procedural details, it directs readers to the corresponding project documentation instead of assuming undocumented behavior.</span></p></body></html><!--EndFragment-->
</body>
</html># YouTube Auto Pause Pro Wiki

**Version:** 2.3.0  
**Latest documented release:** October 24, 2026

## 1. Overview

YouTube Auto Pause Pro is a Chrome extension that automatically pauses YouTube videos when the user switches tabs or browser windows. It uses a background service worker to track tab and window focus and a content script to manage video playback.

The extension includes controls for enabling or disabling auto-pause, optional Picture-in-Picture (PiP) blocking, and a per-tab auto-pause setting introduced in version 2.3.0.

The project uses Chrome Extension Manifest V3 and supports YouTube's single-page application navigation.

## 2. Features

### Automatic Playback Control

- Detects browser tab activation and window focus changes.
- Communicates focus-state changes to open YouTube tabs.
- Provides an enable/disable control through the extension popup.
- Protects manually initiated pauses from unintended automatic playback changes.

### Per-Tab Auto-Pause Control

Introduced in version 2.3.0, the **Auto-Pause for This Tab** toggle allows users to control auto-pause independently for each YouTube tab.

- When disabled for a tab, the video continues playing normally in the background during tab or window switches.
- Each tab's setting is preserved while the tab remains open, including across page refreshes and YouTube single-page application (SPA) navigation.
- Tab-scoped storage is automatically cleaned up when the corresponding tab closes.
- Manual pause protection remains in effect across per-tab state transitions.
- On non-YouTube pages, the popup disables the tab-specific toggle and displays an indicator.

### Picture-in-Picture Control

Version 1.2.0 introduced an optional PiP-blocking feature.

When enabled, the extension attempts to prevent PiP use while the viewing context is inactive. This includes exiting an active PiP session, setting the video's `disablePictureInPicture` attribute, and monitoring `enterpictureinpicture` events. PiP permission is restored when the viewing context becomes active again.

### Dynamic Video Detection

The extension uses a `MutationObserver` to detect video elements that YouTube dynamically creates or replaces. This supports changes to YouTube's page content without relying solely on the initial page load.

### YouTube Navigation Support

The extension handles the following navigation events:

- `yt-navigate-finish`
- `spadated`
- `popstate`

These events help maintain functionality when navigating between videos or using browser history without a complete page reload.

### Popup Status Information

The popup displays live information about video playback and extension status. The documented status information includes the number of playing videos, the total number of detected videos, and whether the extension is enabled.

## 3. Installation

The changelog does not contain a complete installation procedure. It records that version 1.3.0 added a `[README.md](https://github.com/Fraded-Panda-25/youtube-auto-pause-pro/blob/main/README.md)` containing installation, configuration, usage, and troubleshooting documentation.

Refer to the project's [README.md](https://github.com/Fraded-Panda-25/youtube-auto-pause-pro/blob/main/README.md) for installation instructions.

The changelog confirms that the extension uses Manifest V3 and that its content script is injected into pages matching `*.youtube.com/*`.

## 4. Usage and Configuration

### Automatic Pause Control

Use the extension popup to enable or disable automatic pause behavior.

When auto-pause is disabled for an individual tab, that tab continues playback normally during tab or window switches, as documented in version 2.3.0.

### Per-Tab Configuration

Use the **Auto-Pause for This Tab** toggle in the popup, located directly below the Picture-in-Picture control.

The setting applies independently to the selected YouTube tab and persists while that tab remains open, including across refreshes and SPA navigation.

### Picture-in-Picture

Use the PiP toggle in the popup to control whether the extension attempts to block Picture-in-Picture when the viewing context becomes inactive.

### Video Status

The popup's status information helps identify detected videos, currently playing videos, and the extension's enabled state.

For detailed operational instructions, consult the project README.

## 5. Technical Architecture

The changelog identifies the following components and mechanisms:

| Component | Responsibility |
|---|---|
| `manifest.json` | Declares the extension configuration and permissions. |
| `background.js` | Tracks tab and window focus changes and coordinates focus-state updates. |
| `content.js` | Handles video playback control, manual pause protection, navigation events, and PiP behavior. |
| `popup.html` | Defines the popup interface and control layout. |
| `popup.js` | Manages popup controls, settings, and status communication. |
| `popup.css` | Styles the popup interface. |

The extension uses `chrome.storage.local` for persistent settings and `chrome.storage.onChanged` to synchronize changes. The background service worker also listens for `chrome.tabs.onRemoved` to clean up tab-specific storage.

Additional safeguards documented in earlier releases include duplicate-action prevention and handling of rejected `video.play()` promises.

## 6. Changelog Summary

### Version 2.3.0 — October 24, 2026

- Added the per-tab **Auto-Pause for This Tab** toggle.
- Enabled independent auto-pause control for each YouTube tab.
- Preserved per-tab settings across refreshes and SPA navigation while the tab remains open.
- Added automatic cleanup of tab-scoped storage when a tab closes.
- Maintained manual pause protection across per-tab state transitions.
- Added a disabled-state indicator for the tab toggle on non-YouTube pages.

### Version 1.3.0 — August 22, 2026

- Added the Apache License 2.0 license file.
- Added `AGENTS.md` for AI coding-agent development guidelines.
- Added `PROMPT.md` for project requirements and technical specifications.
- Added `README.md` for installation, configuration, usage, troubleshooting, and contribution guidance.

### Version 1.2.0 — August 20, 2026

- Added optional Picture-in-Picture blocking.
- Added a PiP toggle and status display to the popup.
- Initialized storage-backed settings during installation.

### Version 1.1.0 — August 19, 2026

- Added a background service worker for tab and window focus tracking.
- Added YouTube SPA navigation support and dynamic video detection.
- Improved manual pause protection, duplicate-event handling, and playback promise handling.
- Added live popup statistics and storage-backed settings.
- Reworked the content script and popup communication.

### Version 1.0.0 — April 6, 2026

- Initial release with basic auto-pause on tab switches.
- Added a popup enable/disable toggle.
- Established Manifest V3 compliance and YouTube content-script injection.

The published changelog does not list release entries between versions 1.3.0 and 2.3.0.

## 7. Known Limitations

The changelog documents the following limitations:

1. **Browser autoplay policies:** The extension cannot override browser-level policies. If the browser blocks `video.play()`, automatic playback restoration may fail.
2. **YouTube interface changes:** The extension depends on YouTube's DOM structure. Major interface changes may temporarily affect video detection.
3. **Picture-in-Picture compatibility:** PiP blocking depends on the `disablePictureInPicture` property, which may not be supported by every Chromium-based browser.
4. **Rapid focus changes:** Switching focus rapidly across multiple tabs may cause brief audio overlap before playback states are reconciled.

## 8. Contributing

The changelog records the addition of development documentation in version 1.3.0:

- [`[AGENTS.md](https://github.com/Fraded-Panda-25/youtube-auto-pause-pro/blob/main/AGENTS.md)`](https://github.com/Fraded-Panda-25/youtube-auto-pause-pro/blob/main/AGENTS.md): Development guidelines and coding standards for AI coding agents.
- [`[PROMPT.md](https://github.com/Fraded-Panda-25/youtube-auto-pause-pro/blob/main/PROMPT.md)`](https://github.com/Fraded-Panda-25/youtube-auto-pause-pro/blob/main/PROMPT.md): Project requirements and technical specifications.
- [`[README.md](https://github.com/Fraded-Panda-25/youtube-auto-pause-pro/blob/main/README.md)`](https://github.com/Fraded-Panda-25/youtube-auto-pause-pro/blob/main/README.md): Documentation that includes contribution guidance.

Review the relevant project documentation before making changes. The changelog does not specify a required branch strategy, test command, or pull-request procedure.

## 9. License

The project identifies **Apache License 2.0** as its license. The `LICENSE` file was added in version 1.3.0.

Refer to the repository's [[LICENSE file](https://github.com/Fraded-Panda-25/youtube-auto-pause-pro/blob/main/LICENSE)](https://github.com/Fraded-Panda-25/youtube-auto-pause-pro/blob/main/LICENSE) for the complete license terms.

## 10. Project Links

- [[GitHub Repository](https://github.com/Fraded-Panda-25/youtube-auto-pause-pro)](https://github.com/Fraded-Panda-25/youtube-auto-pause-pro)
- [[README and Documentation](https://github.com/Fraded-Panda-25/youtube-auto-pause-pro/blob/main/README.md)](https://github.com/Fraded-Panda-25/youtube-auto-pause-pro/blob/main/README.md)
- [[Full Changelog](https://github.com/Fraded-Panda-25/youtube-auto-pause-pro/blob/main/CHANGELOG.md)](https://github.com/Fraded-Panda-25/youtube-auto-pause-pro/blob/main/CHANGELOG.md)
- [[License](https://github.com/Fraded-Panda-25/youtube-auto-pause-pro/blob/main/LICENSE)](https://github.com/Fraded-Panda-25/youtube-auto-pause-pro/blob/main/LICENSE)

---

**Documentation scope:** This wiki summarizes the repository changelog. Where the changelog does not provide procedural details, it directs readers to the corresponding project documentation instead of assuming undocumented behavior.