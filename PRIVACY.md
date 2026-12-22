# Quip privacy notice

**Version 10.00 — December 2026**

Quip is a free, unofficial Windows utility for custom Rocket League quick chats.

## On your computer

Quip reads an XInput-compatible controller, checks the active window and relevant keyboard states (including the F8 toggle and modifiers), and sends keyboard input when armed in Live mode and the game is focused. Preview mode does not submit messages to the game. Quip does not ask for your Epic Games or Rocket League login.

Your presets, edited phrases, layout, favorites, appearance and preferences are stored in `%LOCALAPPDATA%\Quip\settings.json`. The installer and updater retain local settings copies to make recovery easier. Backup files can contain the same custom phrases and settings as the original file. The local update diagnostics log records operation stages, the app version, timestamps and error types. It does not record chat content, credentials or remote URLs.

Quip does not include analytics, advertising or telemetry. It does not upload your presets, settings or controller inputs. If you export a preset, review its name and text before voluntarily sharing that file.

## Network requests

The automatic update check (optional in Settings > Software updates) requests release metadata from GitHub. When you ask to download an update, Quip retrieves the installer and checksum file from the release feed. GitHub and its content delivery services receive the ordinary network information necessary to handle those requests, such as your IP address. Links opened in your browser are subject to those websites' privacy practices. See [GitHub's privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

Chat messages sent in Live mode are handled by Rocket League and its own systems, not a Quip chat server.

## Deleting local data

Uninstall Quip and choose to remove preferences if desired. Recovery copies of malformed settings are retained for manual recovery; you can inspect or delete those copies in the local settings directory yourself. The original BardChat folder, if present, is not removed by Quip. Download staging files are removed when abandoned or cleaned up after seven days when the updater next runs; downloaded installers you keep separately must be removed manually.

No data is sent automatically with a bug report. Do not publish raw settings, private messages, or identifying information. Review any locally generated files before sharing.

For questions, use the [Quip-Releases issue tracker](https://github.com/QuipLabs/Quip-Releases/issues).
