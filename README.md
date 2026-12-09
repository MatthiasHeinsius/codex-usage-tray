# Codex Usage Tray

[![Build](https://github.com/MatthiasHeinsius/codex-usage-tray/actions/workflows/build.yml/badge.svg)](https://github.com/MatthiasHeinsius/codex-usage-tray/actions/workflows/build.yml)

Codex Usage Tray is a small Windows tray app. It displays Codex usage for the ChatGPT account signed in through the Codex CLI.

This is an unofficial community project. It is not affiliated with OpenAI.

## What it shows

- Remaining 5-hour and weekly allowances reported for the account, with their reset times
- Whether each allowance is being used faster or slower than its window passes
- The signed-in subscription, active Codex model, and recent inference activity
- Inference tokens used today
- Total inference tokens reported for the account
- Live countdowns in a compact view

The tray icon uses an outer ring for the 5-hour allowance and an inner ring for the weekly allowance. When the account reports only one allowance, that allowance uses a single outer ring. The popup omits allowances the account does not report and resizes to fit. The rings and extended-view bars change color continuously from green at 100% remaining through yellow near 50%, orange at 25%, and red at 10%. The app refreshes the limits and countdowns once a minute. It refreshes daily and lifetime activity when you open or switch to the extended view.

The icon beside each allowance compares its used percentage with the percentage of the window that has elapsed. An orange up arrow means use is more than five percentage points ahead of time; a green down arrow means it is more than five points behind. A gray right arrow means the difference is within five points. A clock appears when the reset time has passed. The icon is hidden when there is not enough information to compare pace. Hover over it for a description.

The popup's pixel-art indicator shows Luna, Terra, Sol, or Astra when it can identify the active model from local Codex session logs. Its ring follows the allowance with the least capacity remaining. If several allowances are used up, it follows the one with the latest reset; an unknown reset time also keeps the ring in its used-up state. Other ties favor the 5-hour allowance. Its ring rotates at a speed based on that allowance's use relative to elapsed time, including while Codex is idle. A separate glow shows recent token activity and fades over 15 seconds. When the allowance reaches zero, the ring shows a repeating red flash. During the final 15 minutes before reset, a double flash in the green used for a full ring takes priority, provided no other used-up allowance blocks use for longer. After reset, it flashes cyan for at most five minutes. Waiting for activation, activation updates, and repeated refreshes do not extend that period. A 5-hour reset produces no cyan flash while the weekly allowance is used up. The account line shows the subscription with the active model and its version, such as `GPT-6 Astra`, or `idle` in both views.

The indicator retains each allowance's cyan flash timing separately for the same known account, so switching between five-hour and weekly cannot restart an expired flash. Its activation waiting history clears when the displayed allowance switches. A missing allowance or changed or unavailable account identity clears the corresponding history. Cyan flashes are suppressed when the account identity is unavailable. Loading and failed refreshes retain the existing timing.

## Screenshots

### Extended view

![Extended Codex usage popup](docs/images/extended.png)

### Compact view

![Compact Codex usage popup](docs/images/compact.png)

### Account with only a weekly allowance

When the account does not report a 5-hour allowance, the popup omits that section and resizes to fit.

![Codex usage popup with only a weekly allowance](docs/images/weekly-only.png)

Pin either view to move it. Drag the popup by its outer border or circular activity indicator. It can cross the taskbar and snaps flush or with an eight-pixel gap to every screen edge and the top of the taskbar.

### Tray icon

Hover over the tray icon to see both remaining percentages.

![Codex Usage Tray icon and hover text](docs/images/tray-tooltip.png)

Right-click the tray icon to open the app menu. This example has Windows startup and update checks enabled; both are off on first launch.

![Codex Usage Tray context menu](docs/images/context-menu.png)

## Requirements

- 64-bit Windows 10 or Windows 11
- Codex CLI installed

The portable release includes the .NET desktop runtime. It does not require a separate .NET installation or administrator access.

On first launch without a Codex account, the tray asks before opening a ChatGPT sign-in URL in your browser and shows the full URL in the prompt. After you finish signing in, it retries the account read through app-server. A change to the credential file restarts the connection before that read. If browser sign-in cannot finish, run `codex login` in a terminal and refresh again. If a cached sign-in expires later, the tray first asks Codex to refresh it and offers browser sign-in if that fails; run `codex logout` and then `codex login` if the expired sign-in cannot recover.

## Install

Download [`CodexUsageTray.exe`](https://github.com/MatthiasHeinsius/codex-usage-tray/releases/latest/download/CodexUsageTray.exe) from the [latest GitHub release](https://github.com/MatthiasHeinsius/codex-usage-tray/releases/latest). Move it to a permanent location, then run it. You can also build the executable from source.

Left-click the tray icon to open or close the usage window. A double-click performs the same toggle once. Right-click the icon to refresh the data, reconnect the account, change startup settings, check for updates, open the Codex usage page or project README, read the licenses and notices, or exit.

`Check for updates on startup` is off by default and appears directly below `Start with Windows` in the tray menu. Enable it to check GitHub when the app starts. Use `Check for updates` to run a check manually.

When either check finds a newer release, the app asks before downloading or installing it. If you accept, the app downloads `CodexUsageTray.exe`, verifies its SHA-256 hash and the immutable GitHub Release attestation for that exact tag, replaces the executable in its current folder, and restarts. Releases without a valid attestation are rejected. Windows asks for administrator access only if the executable is in a protected location. A manual check reports when the installed version is current or the check fails. Startup checks stay silent when no update is available or GitHub cannot be reached.

Each update check has a 60-second deadline, including reading the release metadata. The download and attestation verification share a separate 60-second deadline. Update executables are limited to 250 MiB; release metadata and attestation responses have smaller limits. If the download stalls or fails, the app removes the partial file and lets you try again. The installer carries the verified executable hash through the helper and administrator handoff, checks the executable before copying or starting it, and blocks changes to those files while they are in use.

`Start with Windows`, `Auto-start allowance window`, and `Notify on allowance changes` are off on first launch. `Start with Windows` creates a shortcut that appears in Windows Startup Apps. Keep the executable at the same path after enabling this setting because the shortcut points to that file.

The executable is not code-signed, so Windows SmartScreen or antivirus software may warn about it.

### Verify a download

Releases from v1.5.5 onward include a GitHub build-provenance attestation. With the GitHub CLI installed, verify a downloaded executable before running it:

```powershell
gh attestation verify .\CodexUsageTray.exe `
  --repo MatthiasHeinsius/codex-usage-tray `
  --signer-workflow MatthiasHeinsius/codex-usage-tray/.github/workflows/release.yml
```

To require a particular release tag, also pass `--source-ref refs/tags/vX.Y.Z` with the version you downloaded. Releases up to and including v1.5.2 predate build attestations. For immutable releases, use `gh release verify-asset vX.Y.Z .\CodexUsageTray.exe --repo MatthiasHeinsius/codex-usage-tray` to verify the file against the published release. Build provenance identifies the source and workflow that produced the executable; it does not provide a Windows code-signing certificate. The application's updater verifies the GitHub Release attestation, while the command above verifies the same release manually.

## Features

Use the view button to switch between compact and extended modes. Compact mode shows each reported allowance's remaining percentage and countdown; hover over a countdown for its reset date and time. Extended mode shows the reset date and time, progress bars, and inference totals.

The pin button keeps the popup open and above other windows. While pinned, drag the popup by its outer border or the circular activity indicator to move it. The popup snaps either flush with the screen and taskbar edges or with an eight-pixel gap. A pinned popup keeps its position when hidden. An unpinned popup opens next to the tray.

`Auto-start allowance window` activates a 5-hour or weekly allowance that has 100% remaining by sending an ephemeral `Hi` request with GPT-6 Luna when the signed-in account offers it, GPT-5.6 Luna if available instead, or that account's default Codex model otherwise. This request consumes Codex inference. The app sends it only when every reported allowance has some capacity left. The app confirms activation when the allowance reset time changes on a later one-minute refresh. It makes one initial request and up to three retries for each activation. A used-up allowance waits for its reset; other command failures retry after five minutes. Retry counts reset when the application restarts.

`Notify on allowance changes` reports when an allowance becomes used up and when it resets. Notifications are off by default, combine simultaneous 5-hour and weekly events, and do not repeat when the application starts or retries an activation.

## Usage data and privacy

The app starts one Codex CLI app-server process for its first usage read and keeps it open. Scheduled and manual refreshes use that connection for allowance limits, account identity, token usage, and sign-in recovery. Before an exchange, it restarts the process if the prior exchange failed, if `auth.json` changed after an external `codex login`, `codex logout`, or account switch, or if the child is 30 minutes old. It closes the process when the tray exits. Scheduled refreshes still poll once per minute; the app-server's sparse notifications do not replace account reads. The app checks only the credential file's existence, size, and modification time. It does not read, copy, or store its contents.

To switch accounts, run `codex logout` and then `codex login` in a terminal. The tray detects a changed `auth.json` on its next read. An account change stored only in the OS credential manager may take until the next 30-minute process renewal to appear. Use **Reconnect account** in the tray menu to restart the tray's connection and read the current CLI account immediately. This does not sign out the CLI or other Codex clients.

If the sign-in expires, the app asks Codex to refresh it and, after confirmation, can start ChatGPT browser sign-in. Authentication failures restart the connection so unfinished replies from the failed read cannot be mistaken for new replies. Optional allowance activation also uses the app-server connection. It requires a known account email and checks that the account still matches the usage read, then lists the account's available models and starts an ephemeral, read-only thread with the selected model. It sends `Hi`, waits for the turn to complete, and unsubscribes. App-server loads applicable user configuration and exec-policy rules. The activation thread requests no tools.

The activity indicator watches recent files in `%USERPROFILE%\.codex\sessions` and `%USERPROFILE%\.codex\archived_sessions` for token activity and model names. Files elsewhere under `.codex` do not supply activity. At startup, it considers files modified within the last two days, reading newest first until it finds 12 sessions with eligible token activity or runs out of candidates. It ignores internal `codex-auto-review` sessions when choosing the active model and activity state; review-only and tokenless files do not count toward the startup limit. This filter does not change inference totals. It reads these files locally and does not change them.

When first observing a session, the indicator reads its complete records from the start in the background so earlier model metadata remains available even in large logs without delaying the popup. Later reads resume after the last complete record, checking that record still matches before reusing the saved position. Each pending batch publishes only the final activity, after model identification and review-session filtering.

The account service may publish daily token buckets a day late. If today's bucket is missing, the app totals `token_usage_record` entries from the local Codex session history. If the account total ends with yesterday's data, the app adds today's local total to the displayed inference total. Routine allowance refreshes retain activity only while the signed-in account email remains the same. If the email changes or is unavailable, retained token figures clear until the next activity read. On a new local date, today's retained activity clears while the lifetime total remains available with its observation time.

A detected account change also resets pending allowance activation attempts and the allowance transition baseline, so the new account's first refresh does not produce a notification based on the previous account. Saved activation markers are matched to a hash of the account email, so another account cannot inherit them.

The app does not upload the usage data it reads from the account or local history. Update checks contact the GitHub releases API. When you accept an update, the app downloads the executable and obtains its Release attestation from GitHub's API and trust metadata from `tuf-repo.github.com`. The optional auto-activation feature only sends the `Hi` request described above.

Local history reads process complete records in chunks and retain unfinished records for the next refresh. Records larger than 8 MiB, malformed records, and invalid token counts are ignored. If a local total exceeds the supported integer range, account data remains available without that local total. Canceled or interrupted reads can retry without skipping or counting records twice.

The app stores its view, update, allowance activation, and notification preferences and its account-specific activation markers under `HKEY_CURRENT_USER\Software\CodexUsageTray`. The optional Windows startup shortcut is in the current user's Startup folder.

If Windows denies access to saved preferences, the app uses the first-launch defaults. A blocked popup-view save still lets you change views for the current session. Other preference changes report save failures and restore the previous menu checkmark.

## Build from source

Install [.NET SDK](https://dotnet.microsoft.com/download) 11.0.101 or a later 11.0.1xx patch, as configured in [`global.json`](global.json). The SDK uses the latest installed patch in that feature band. To run tests or run the app from a framework-dependent build, install the [.NET 10 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/10.0). The portable release bundles the runtime pinned in the application project. Then run:

```powershell
dotnet build .\CodexUsageTray.slnx -c Release
dotnet test --solution .\CodexUsageTray.slnx -c Release --no-build
```

The test project uses xUnit.net 4 and Microsoft Testing Platform v2. To collect a Cobertura report with the MTP coverage extension, run:

```powershell
dotnet test --solution .\CodexUsageTray.slnx `
  -c Release `
  --results-directory .\TestResults `
  --coverage `
  --coverage-output-format cobertura
```

To create the self-contained Windows x64 executable, double-click `build-release.cmd` or run:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\build-release.ps1
```

The script checks the SDK selected by `global.json`, clears `artifacts/win-x64`, publishes the application, and runs its smoke test. The build and release workflows use this same script and install the SDK from `global.json`. The release workflow also checks that the tag's commit belongs to `main`, checks runtime freshness, writes `SHA256SUMS.txt`, attests the executable, and uploads the release assets.

See [repository maintenance](docs/repository-maintenance.md) for dependency updates, release permissions, and GitHub protections.

The `--self-test` command is intentionally a small smoke test for the published
artifact. It verifies that the packaged executable can create its popup and tray
icon and read its embedded legal notices. Detailed behavior belongs in the xUnit
test project.

If Codex is installed somewhere unusual, set `CODEX_USAGE_CODEX_PATH` to the full path of `codex.cmd` or `codex.exe` before starting the app.

The repository includes an asset generator for maintainers. It uses synthetic figures and does not read account data:

```powershell
dotnet run --project .\tools\CodexUsageTray.ScreenshotGenerator -- .\docs\images
dotnet run --project .\tools\CodexUsageTray.ScreenshotGenerator -- --app-icon .\src\CodexUsageTray\Assets\CodexUsageTray.ico
```

## Current limitation

The Codex app-server marks the account usage method as experimental. A future Codex CLI release may change it. If that happens, the app reports the error instead of estimating the missing figure.

## License

Codex Usage Tray is available under the [MIT License](LICENSE). Licenses and
copyright notices for bundled, external, build, and test dependencies are in
[`THIRD-PARTY-NOTICES.txt`](THIRD-PARTY-NOTICES.txt). Published build artifacts
and local publish output include both files beside the executable. The executable
also embeds both documents and exposes them through `Open licenses and notices`
in the tray menu, so automatic executable-only updates retain the current texts.
