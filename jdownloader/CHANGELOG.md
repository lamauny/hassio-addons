# Changelog

## v26.12.1 (2026-12-05)

- Updated baseimage to version 4.15.3, which brings the following changes:
  - Fixed web interface failing with an error when the browser reclaims an idle H.264 decoder.
  - Fixed web interface not painting the newest decoded full-screen frame.
  - Fixed web interface failing with an error when the browser window is resized.
  - The underlying distro packages have been updated to get all security updates.

## v26.11.2 (2026-11-26)

- Updated baseimage to version 4.15.1, which brings the following changes:
  - Fixed issue that could affect application window display.

## v26.11.1 (2026-11-25)

- Updated baseimage to version 4.15.0, which brings the following changes:
  - Added web microphone support.
  - Added H.264 encoding support for a moving screen in the web interface.
  - Web audio sample rate is now 48000 Hz.
  - Web audio now skips near-silence.
  - The web interface now shows the browser's own mouse pointer.
  - Improved responsiveness of screen updates in the web interface.
  - Fixed one-pixel border showing above the main application window.
  - Fixed main window un-maximizing on Alt+drag.
  - Fixed web audio staying off after the web interface reconnects.
  - Fixed idle JPEG refresh delaying the next interaction.

## v26.09.1 (2026-09-22)

- Updated baseimage to version 4.14.0, bringing the following changes:
  - The web interface can now be installed as an application on a computer or phone.
  - Fixed host clipboard synchronization disabling itself.

## v26.08.2 (2026-08-17)

- Updated baseimage to version 4.13.2.

## v26.08.1 (2026-08-11)

- Updated baseimage to version 4.13.1, bringing the following changes:
  - Host clipboard sync can now be controlled via environment variable and web UI toggle.
  - Improved reliability and security of the web interface.
  - Improved reliability and security of services.

## v26.07.2 (2026-07-13)

- Updated baseimage to version 4.12.6, bringing the following changes:
  - Fixed regression causing container startup failure when the container engine automatically mounts files under `/run`.
  - Read-only filesystem support now requires exposing `/run` as a tmpfs.

## v26.07.1 (2026-07-08)

- Updated baseimage to version 4.12.5, bringing the following changes:
  - Added the ability to run the container with read-only filesystem.
  - Added the ability to configure the shell used by the web terminal.
  - Enabled window shadows to improve support of GTK4 applications.
  - Switched to fastcompmgr as the X compositor.
  - Updated TigerVNC to version 1.16.2.
  - Updated noVNC to version 1.7.0.
  - Improved web authentication compatibility with reverse proxies by using relative redirects.
  - Force usage of the local X display to avoid connecting to the host X server in Docker host network mode.

## v26.03.1 (2026-03-14)

- Updated baseimage to version 4.11.3, bringing the following changes:
  - Enable xcompmgr output only when debug is enabled.
  - Enhanced self-signed certificates by including the Subject Alternative Name (SAN) and using the container hostname instead of a dummy domain name.

## v26.02.3 (2026-02-22)

- Updated baseimage to version 4.11.2, bringing the following changes:
  - Fixed X server failing to find the appropriate Mesa driver on some setups.

## v26.02.2 (2026-02-19)

- Updated baseimage to version 4.11.1, bringing the following changes:
  - Fixed issue where taking ownership of directory would fail.

## v26.02.1 (2026-02-18)

- Updated baseimage to version 4.11.0, bringing the following improvements:
  - Added a web terminal providing shell access to the container.
  - Fixed audio being paused when switching to another browser tab.
  - Web file manager is now displayed in a modal window.
  - Fixed several web file manager issues:
    - Uploading zero-byte files no longer fails.
    - Interrupted uploads no longer interfere with other uploads.
    - Error reporting is now more accurate.
  - Improved web services server stability and reliability.
  - Updated TigerVNC to 1.16.0 and X server to 21.1.21.

## v26.01.1 (2026-01-04)

- Updated baseimage to version 4.10.6, which brings the following changes:
  - On Mac devices, fixed conversion of Command+<Key> shortcuts to the proper Alt+<Key> shortcuts for Linux applications.

## v25.12.3 (2025-12-22)

- Updated baseimage to version 4.10.5, which brings the following changes:
  - Fixed key combinations in some Linux applications broken by the Command key remapping.

## v25.12.2 (2025-12-20)

- Updated baseimage to version 4.10.4, which brings the following changes:
  - Web audio is now automatically re-enabled upon first user interaction.
  - Improved robustness of GPU devices detection.
  - Command key on Mac devices has been remapped to better match Linux application interactions.

## v25.12.1 (2025-12-07)

- Updated baseimage to version 4.10.3, which brings the following changes:
  - Added hardware acceleration support for the X server.
  - Added seamless clipboard synchronization for Chromium-based browsers.
  - Added web notification service to forward desktop notifications to the browser.
  - Added the ability to restrict web and VNC connections from localhost only.
  - Added web server support for TLS 1.3.
  - Removed web server support of static Diffie-Hellman parameters file (no longer needed in modern TLS configurations and ECDHE).

## v25.07.2 (2025-07-27)

- Take ownership of the output directory only if it is not writable.
- Updated baseimage to version 4.9.0.

## v25.07.1 (2025-07-05)

- Updated baseimage to version 4.8.2, which brings the following changes:
  - Fixed automatic reconnect of the web interface when web authentication is enabled.
  - Fixed some resources that could not be accessed behind a reverse proxy based on URL path.

## v25.06.2 (2025-06-25)

- Updated baseimage to version 4.8.1, which brings the following changes:
  - Fixed crash with some binaries on systems using old kernel.

## v25.06.1 (2025-06-21)

- Updated baseimage to version 4.8.0, which brings the following changes:
  - Added automatic reconnect support of the web interface.
  - Added web file manager.
  - Updated noVNC to version 1.6.0.
  - Updated web UI components (Bootstrap).
  - Do not ask VNC password when accessing the web interface and web authentication is enabled.
