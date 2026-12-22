# Safety & security

Quip is unofficial software, not affiliated with or approved by Psyonix, Epic Games or the named creators. We cannot guarantee that third-party input automation complies with every game policy, platform, competitive event or anti-cheat configuration. Review current game rules before use; stop using Quip if it conflicts with them. Avoid automated spam or disruptive behavior.

## What Quip does

- Reads a supported controller and checks that the game is foregrounded before live input.
- Uses Windows keyboard input to open regular text chat, enter a chosen phrase and submit it.
- Keeps settings and update diagnostics local.
- Checks for new versions through a fixed HTTPS GitHub release feed.

Quip does not inject code into the game, read game memory to automate play, modify game files, require account passwords or grant gameplay advantages. You must manually unbind native controller quick chat actions and check normal text chat bindings first. Use Preview mode to rehearse before enabling Live mode; pause before returning to menus.

## Download integrity and limitations

Get the installer from the [official QuipLabs release feed](https://github.com/QuipLabs/Quip-Releases/releases). This build is unsigned unless explicitly stated otherwise; Windows or antivirus software may flag unfamiliar programs. Do not turn off your antivirus, override warnings blindly or install files you do not trust.

The updater checks the installer size and SHA-256 checksum against the release manifest (and GitHub's published asset digest when available). These checks detect mismatched or corrupted downloads; they are not a code signature and cannot protect against all publisher-account compromises. Quip closes when the normal interactive installer is launched and does not silently install an update.

To verify a downloaded installer, run in PowerShell in its download folder:

```powershell
Get-FileHash .\QuipSetup.exe -Algorithm SHA256
```

Compare the displayed digest to the entry for QuipSetup.exe in the SHA256SUMS.txt file from the same release. A match does not prove the executable is harmless.

## Report concerns

For ordinary bugs and non-sensitive concerns, open an issue at [Quip-Releases](https://github.com/QuipLabs/Quip-Releases/issues). Include the Quip version, Windows version, reproducible steps, and any relevant antivirus detection name. Do not post private settings, credentials, personal paths, exploit details or other sensitive information. For a potentially exploitable security issue, use GitHub's private vulnerability reporting if enabled; otherwise open a minimal issue requesting a private contact route without publishing technical details.

Quip is presently freeware, not an open-source project. The source code is private. We welcome independent safety reviews and will investigate reported concerns without asking users to disable protections.
