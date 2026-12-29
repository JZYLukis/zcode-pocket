# ZCode Pocket

**English** | [简体中文](README.zh-CN.md)

A native mobile client (Flutter) for the ZCode desktop app — primarily
Android, with experimental iOS support (sideload an unsigned IPA, see
[iOS](#ios)). It brings multi-computer management, the task home, streaming
conversations, approval interactions, branch selection, usage stats and more
to your phone, keeping interaction habits consistent with the desktop. It
connects to ZCode's official Web Remote Control channel (relay + V4
protocol); you need your own ZCode account and a running desktop.

> **Unofficial project disclaimer**: This is a community-driven third-party
> client. It is not affiliated with, authorized by, or endorsed by
> ZCode / Zhipu. The ZCode name belongs to its owner. Protocol behavior is
> implemented against the official open-source implementation; no official
> runtime code is included. UI strings are generated from the official
> open-source localization resources (Apache 2.0; see third-party notices).
>
> **Service usage notice**: This repository contains client code only. When
> using it with the official ZCode service you must comply with the official
> terms of service (zcode.z.ai/cn/terms) — the current terms default to
> non-commercial personal research and study; commercial use requires a
> separate agreement with the provider.

## Screenshots

> All content shown (accounts, projects, conversations) is demo data produced
> by the built-in demo mode — no real usage records.

**Demo video** (26s: streaming output → tool calls → permission approval → done)

https://github.com/user-attachments/assets/4e81ba59-6d69-4316-a5fc-67955c261c47

**Light**

| Task home | Conversation: streaming and tool calls |
|---|---|
| ![Task home](docs/screenshots/home-en.png) | ![Conversation](docs/screenshots/conversation-en.png) |
| **Approval interaction (Bash permission)** | **Model & thinking level** |
| ![Approval](docs/screenshots/approval-en.png) | ![Model sheet](docs/screenshots/models-en.png) |
| **Usage stats (heatmap / trends / quota)** | **Workflow runs and artifacts** |
| ![Usage](docs/screenshots/usage-en.png) | ![Workflows](docs/screenshots/workflows-en.png) |

**Dark**

| Task home | Conversation: streaming and tool calls |
|---|---|
| ![Task home](docs/screenshots/home-dark-en.png) | ![Conversation](docs/screenshots/conversation-dark-en.png) |
| **Approval interaction (Bash permission)** | **Usage stats** |
| ![Approval](docs/screenshots/approval-dark-en.png) | ![Usage](docs/screenshots/usage-dark-en.png) |

**Foldable unfolded / wide-screen dual pane** (task list + conversation)

![Dual pane](docs/screenshots/dual-pane.png)

## Features

- Multi-computer / multi-account management (parallel online, isolated
  profiles, computer nicknames, read-only task snapshots of other computers)
- Account ↔ computer wiring view in Settings: a two-column account/computer
  graph shows bindings, online state, and account switches; tap to switch or
  rebind, with multiple computers per account at a glance
- Live multi-computer home summary: with "Show tasks from other computers"
  enabled, the home screen aggregates projects and tasks from up to 3 online
  computers of the active account, with computer badges on cards and groups;
  switch computers when creating a task
- Task home: all tasks grouped by time/project, project ordering (follows
  the desktop sidebar by default), pin, archive, batch actions
- Official rewards (off by default): enable "Official welfare features" in
  Settings → Welfare Center to use (while off, no official reward lookups,
  home cards, or reward reminders run). Once enabled, the home screen shows
  and claims rewards for the active
  account only, while Settings → Welfare Center lists reward package balances
  and campaign status across signed-in accounts for manual, account-by-account
  claiming (no batch "claim all" button). Claiming from Welfare Center first
  requires explicit account/reward confirmation and a quick arithmetic check
  before the official Aliyun Captcha 2.0 check (usually automatic, or a slide
  puzzle when requested), alongside cooldown-limited local "Official reward
  notifications" that jump straight to Welfare Center. Viewing and claiming
  connect directly to the official ZCode service from the phone (not via the
  desktop); requests report the official client's version string (the service
  only delivers to and accepts official client versions), while platform, app
  name, and other identity headers truthfully report this app. If the official
  service changes its policy or requests removal, direct mobile claiming will
  be removed promptly
- Conversations: streaming output, tool-call display, approvals, subagent
  list & drill-down, context compaction, in-conversation full-text search,
  notification deep links; PDFs referenced in an assistant reply appear as
  file cards that preview in-app (≤16MB)
- Projects / branches: workspace project tree, branch picker for new chats
- Input: persistent drafts (isolated per computer/account/workspace/
  conversation), offline send queue, attachments (up to 10 per message;
  image, text and PDF attachments preview in-app — the text/PDF preview is
  verified on desktop 4.2.0), screenshot annotation, voice input (system
  recognizer; device-dependent — see "Voice input")
- Workflows: run catalog, artifact viewing (text/HTML preview; images and
  PDFs in-app after "Collect artifacts"), starting saved workflows from the
  task home
- Usage: subscription usage, heatmap (total / per-model), daily and
  per-model breakdowns and trends, credits-pack balance (needs desktop 4.2.0
  and the official service enabling it for the account); a home-screen
  usage quick sheet across accounts, with optional external plan quota
  queries (Kimi Coding, OpenCode Go, GLM Coding Plan, Xiaomi MiMo Token
  Plan, Ollama Cloud, Command Code) using your own API keys
- Model pickers: grouped by provider / plan, with a "vision" badge on
  models that accept image input
- Appearance: light/dark themes, Chinese/English UI, foldable-unfolded and
  wide-screen dual pane, font scaling
- About page: unofficial disclaimer, service-terms notice, privacy notes,
  project license and third-party notices (bundled offline), and the
  "What's new" notes shown after an update

## Why a native app?

ZCode already provides an official web remote control: nothing to install,
always up to date, and entirely adequate for a quick check-in or light
interaction. This app doesn't replace it — it uses the same official channel
and account system — and fills gaps that a browser page leaves on a phone:

- **The task can reach you when you are away from the desk.** With
  "approval alerts" enabled, a foreground service keeps the connection to
  the official channel and posts system notifications in the background:
  waiting for approval / waiting for input, task completed / failed, goal
  verification results, and an aggregated "completed N tasks while you were
  away"; tapping one opens the task. Mobile browsers suspend or reclaim
  background tabs; they cannot keep a connection alive or raise system
  notifications the way a foreground service can. **The trade-off is
  battery**: the switch is off by default; when off, the app disconnects
  about 90 seconds after backgrounding and there are no live background
  notifications.
- **Interruptions are normal on a phone.** Drafts are saved locally per
  computer / account / workspace / conversation and survive process death;
  text messages typed while disconnected wait in a local queue and are sent
  in order after reconnecting; connections self-heal and the app reattaches
  when it returns to the foreground. This state lives on the device, not in
  a page that must stay open.
- **System-level entry points and capabilities.** Long-press the launcher
  icon to jump to "New task" or the recent session; pair a computer by QR
  code; annotate a screenshot before sending it; dictate with the system
  speech recognizer; optionally lock the app with the device credential or
  a separate PIN, verified on cold start and after auto-lock.
- **Foldables and multiple computers.** Unfolded (≥600dp) shows a
  persistent dual pane — task list on the left, conversation on the right;
  folded stays single-pane. Multiple desktops connect in parallel with
  isolated profiles, nicknames and read-only task snapshots of the others;
  credentials are stored in the Android Keystore.
- **Conversation interactions rebuilt for a phone.** Long conversations
  load older history without jumping, in-conversation full-text search,
  "back to the start of this turn", one-question-at-a-time prompt cards,
  usage charts sized for phone widths, and plain-language error messages.

The background guarantees above (foreground-service keep-alive, live
background notifications, the Android Keystore) exist on Android only; iOS
behaves differently (credentials go to the iOS Keychain and app data is
likewise kept out of iCloud backup) — see [iOS](#ios).

**Stated plainly:** if you are at your desk most of the time and only glance
at progress on your phone now and then, the official web remote is enough.
The scenario this app is really for is narrow but real: **you are away from
the desk, an agent is running a long task, and it needs a human decision.**
The app also does not remove the protocol's own limits — one terminal per
desktop, off-peak tasks not editable from the phone, video and Office
attachments not previewable on the phone — see
[Known limitations](#known-limitations).

## Requirements

- Android 7.0+ (minSdk 24; arm64 / armv7 / x86_64, arm64 recommended)
- iOS 15.0+ (iPhone only, portrait; experimental — sign an unsigned IPA
  yourself, see [iOS](#ios))
- A ZCode account you can sign in with, and a running desktop (or cloud
  session)
- Logical screen width 320dp–840dp (narrow screens stay portrait-locked; wide
  screens, tablets, and unfolded foldables with short edge ≥600dp follow
  system rotation)

Desktop compatibility (pairing uses the account-based channel, which needs
desktop **3.16+**):

| Desktop version | Status |
|---|---|
| 4.2.2 – 4.2.3 | Assessed against the official installer package: fully protocol-compatible with 4.2.1, zero breaking changes, ready to connect with no adaptation needed (remote access defaults to shared mode on upgrade); verified on device |
| 4.2.1 | Assessed against the official installer package: zero breaking changes, no adaptation needed; verified on device |
| 4.2.0 | Assessed against official sources and the installer package: zero breaking changes; since 1.1.1 the app supports 4.2.0's text/PDF attachment preview, credits-pack balance and subagent naming rules; verified on device |
| 4.1.2 | Assessed against the official installer package and 4.0.0–4.2.0 source diff: zero breaking changes; since 1.1.0 supports built-in subagent 3-state, parked state and latest-turn file-changes entry, and since 1.1.1 adapts to inactive-workspace open rejection; verified on device |
| 4.0.0 | Assessed against official sources and the installer package: zero breaking changes; since 1.1.0 supports optional file rewind on edit-resend and parallel workflow stage progress; verified on device |
| 3.19.1 | Assessed against the official installer package: zero breaking changes, no adaptation needed; verified on device |
| 3.19.0 | Assessed against the official installer package: zero breaking changes, no adaptation needed; verified on device |
| 3.18.2 | Assessed against the official installer package and sources: zero breaking changes, no adaptation needed; verified on device |
| 3.18.0 – 3.18.1 | Assessed against official sources: zero breaking changes; 3.18.1 fixes website login failures in mainland China (benefits this app's login page) |
| 3.17.x | Verified on 3.17.1 on-device; 3.17.2 reviewed against official sources |
| 3.16 – 3.16.3 | Verified end-to-end (pairing, tasks, conversations) |
| 3.15.x | Legacy QR pairing only (old channel; no longer exercised by the maintainer) |
| 3.14 and earlier | Untested |

The protocol is additive by design: unknown message types and fields are
ignored rather than rejected, so a newer desktop usually keeps working — but
verify after major desktop upgrades before filing a protocol bug.

## iOS

Since v1.1.0 the iOS build is public as **experimental**: it is not on the
App Store and does not use TestFlight. Only an **unsigned IPA** is published,
and you install it by signing it with **your own Apple ID** (sideloading).
Features are mostly on par with Android; the differences are listed below.
Real-device verification has been limited, so treat it as a version that
works but is still being polished.

### Installing on iOS

1. Download `zcode-pocket-<version>-ios-unsigned.ipa` from
   [Releases](https://github.com/JZYLukis/zcode-pocket/releases) and check its
   SHA-256 against the `SHA256SUMS` file published alongside it.
2. Install a signing tool on your computer: [Sideloadly](https://sideloadly.io)
   (Windows / macOS) or [AltStore](https://altstore.io) (AltServer on
   Windows / macOS).
3. Connect the iPhone with a cable, then follow the tool's instructions to
   sign in with your own Apple ID and sign and install the app.
4. If the first launch says "Untrusted Developer", trust the developer under
   Settings → General → VPN & Device Management (the normal iOS sideloading
   step; menu names vary slightly between iOS versions).
5. A free Apple ID signature expires after 7 days, after which the app will
   not open; re-sign (refresh) it with the **same Apple ID** to keep using it.
   The exact steps and limits follow your signing tool's instructions.

### Differences from Android

1. **No background connection.** iOS has no foreground service. While the app
   is in the foreground, notifications arrive in real time; once the app goes
   to the background iOS suspends it, so the connection cannot be relied on
   and there are **no live background notifications**; on return the app
   reconnects and back-fills a summary such as "completed N tasks while you
   were away / waiting for your approval". Android's "approval alerts" background
   keep-alive does not exist on iOS. Approval notifications use the
   time-sensitive interruption level, which Focus modes do not mute by default.
2. **No in-app updates.** The iOS build hides the "Software update" entry; a
   new version means downloading the IPA again and re-signing it (re-signing
   with the same Apple ID normally installs over the existing app).
3. **Voice input** uses Apple's speech recognition (Siri and Dictation must be
   enabled in system settings; available languages depend on what Apple
   offers in your region).
4. **App lock** supports Face ID / Touch ID / the device passcode (system
   verification UI); the "screenshot protection" switch is hidden on iOS (no
   equivalent capability); while the app lock is active, the app-switcher
   snapshot shows the lock screen instead of content.
5. **QR pairing** has a live camera preview on iOS, and pasting a pairing
   link also works.
6. **Attachments** can be picked from the Files app; "Photos" in the plus
   sheet picks from your photo library (HEIC photos are converted to JPEG
   before sending). Image, text and PDF attachments preview in-app here
   too; PDF pages are rendered by the system PDFKit framework.
7. **Local network**: the first time the LAN fallback channel is used, iOS
   asks for "Local Network" permission.
8. **Shortcuts**: long-pressing the home-screen icon still offers the two
   shortcuts (new task / recent session); their titles are Chinese only for now.

### iOS privacy

- Account credentials live in the iOS Keychain (readable after first unlock;
  not synced through iCloud Keychain and not migrated to other devices).
- The app data directory is excluded from iCloud backup (the same stance as
  Android's disabled cloud backup).
- **Uninstalling the app does not clear account data in the Keychain** (iOS
  system behavior). To remove it completely, delete the computers and
  accounts in the app first, then uninstall.
- After re-signing with a **different Apple ID**, whether previously saved
  login data can still be read is **not verified yet**.

### Known limitations (iOS)

- iPhone only (no iPad), portrait.
- Free Apple ID signatures expire after 7 days and must be refreshed with the
  same Apple ID.
- No live background notifications and no in-app updates (differences 1 and 2
  above).
- After re-signing with a different Apple ID, existing login data is
  unverified.

### Verification status

The iOS build has been sideloaded and used on a physical iPhone, but it has
**not gone through systematic acceptance across devices and scenarios**, so
coverage is limited. PDF preview has only been build- and launch-verified;
how real PDF pages render on an iPhone has not been verified on a physical
device. Bug reports are welcome — please include your iOS version, device
model, and the signing tool you used.

## Installation

Grab a prebuilt APK from [Releases](https://github.com/JZYLukis/zcode-pocket/releases)
(most phones: `arm64-v8a`) — or build from source below. Before mixing the two,
read [Signing and switching builds](#signing-and-switching-builds): the
signatures differ and switching requires uninstalling, which erases local data.
Per-version changes and upgrade notes are in [CHANGELOG.md](CHANGELOG.md).

For iOS the distribution differs: download an unsigned IPA and sign it
yourself — see [iOS](#ios).

## Verifying downloads

You don't have to trust the APKs — you can verify them:

1. **Signature**. All prebuilt APKs are signed with the same release key:

   ```
   Certificate SHA-256: 2e079b31d61d3f6fbbc5aa4fc9ed0cb0d2787b4de7e558345b630a59c546b681
   ```

   This fingerprint will not change across versions (changing it would break
   updates for every installed user; if it ever must, the change will be
   announced in a release). Verify with:

   ```bash
   apksigner verify --print-certs zcode-pocket-<version>-arm64-v8a.apk
   ```

2. **Checksums**. From v1.0.1 onward, every release ships a `SHA256SUMS`
   file listing the SHA-256 of every published asset (including the unsigned
   iOS IPA from v1.1.0 onward); digests for v1.0.0 (and the re-signed v1.0.2
   APKs) are also kept in the CHANGELOG.md "Checksums" sections. Put the file
   next to your download and run `sha256sum -c SHA256SUMS`, or compare a
   single file with `sha256sum <apk>`.

3. **Provenance**. Each release is built from this repository at the release
   tag (recorded in the release notes). From v1.0.1 onward, public release
   packages (APKs and iOS IPAs) use plain SemVer matching the release tag
   (e.g. `1.1.1`), while the initial v1.0.0 release embedded the commit it
   was built from (`1.0.0-7fe66058e900`); check an APK with
   `aapt dump badging <apk> | head -1`. CI builds the same tree on every push
   (analyze + tests + debug and release compile), so the released source is
   continuously machine-verified. Self-built APKs are debug-signed unless you
   configure your own keystore (see below), so their signature will differ by
   design.

**The iOS IPA is unsigned**, so there is no certificate fingerprint to
verify: check its SHA-256 against `SHA256SUMS` in the release. The IPA is
built from the corresponding tag's code on GitHub Actions in the public
repository; the run is listed under the "iOS IPA (unsigned)" workflow on the
Actions page. The signing tool signs it with your own certificate when you
install, so the Android fingerprint above does not apply.

## Build

```bash
cd app
flutter pub get
flutter build apk --split-per-abi
```

Without `app/android/key.properties`, release builds fall back to debug
signing (fine for personal use); configure your own signing for wider
distribution.

iOS (needs macOS + Xcode):

```bash
cd app
flutter build ios --release --no-codesign
```

The output is unsigned; see [iOS](#ios) for signing and installation.

### Signing and switching builds

The prebuilt APKs are signed with the maintainer's release keystore. A build
made from this repository without `app/android/key.properties` uses the
Android debug keystore instead, so the two have **different signatures**.

Android refuses to update an installed app with an APK signed by a different
key (`INSTALL_FAILED_UPDATE_INCOMPATIBLE`). To switch between the prebuilt APK
and your own build you must uninstall the old app first. **Uninstalling erases
local data** — signed-in accounts, paired computers, drafts, the offline send
queue — and there is no cloud backup (`allowBackup=false`).

To keep receiving updates without uninstalling, always build with the same
keystore and keep using that build. Fill four keys in
`app/android/key.properties` (values from your own keystore):

| Key | Meaning |
|---|---|
| `storeFile` | keystore path (relative paths resolve inside `app/android/app/`) |
| `storePassword` | keystore password |
| `keyAlias` | key alias |
| `keyPassword` | key password |

Do not commit the keystore or this file; the repository `.gitignore` already
excludes them.

### Voice input

Speech recognition uses the standard Android system service
(`SpeechRecognizer`) — no keys or extra setup required. Whether it works
depends on the device: it is directly usable on devices that ship a working
recognition service (typically devices with Google speech services), and
the entry hides itself when the device reports none. A few system builds
report a recognition service but never return results to third-party apps;
there the entry is shown but fails after about 10 seconds. Optional
transcript polishing supports Zhipu / DeepSeek / Kimi with your own API keys
in settings.

## Background & battery

- The app disconnects about 90 seconds after backgrounding (by design) and
  reconnects automatically on return.
- With the "approval alerts" switch enabled it stays connected in the
  background for real-time alerts, with correspondingly higher battery use.
  For stable background behavior on vendor ROMs, allow
  **auto-launch / associated launch / background activity** for this app in
  system settings (location varies by vendor, usually under battery or
  startup management).

## Privacy

- No telemetry, no third-party analytics, no ads. Conversation and task data
  go only to the ZCode desktop / official service you configure.
- Account credentials are stored in the Android keystore; Android backup is
  disabled (`allowBackup=false`), so app data is not copied into cloud
  backups.
- **iOS**: account credentials live in the iOS Keychain (readable after
  first unlock; not synced through iCloud Keychain and not migrated to other
  devices).
- **iOS**: the app data directory is excluded from iCloud backup (the same
  stance as Android's disabled cloud backup).
- **Uninstalling on iOS does not clear the Keychain** (system behavior). To
  remove it completely, delete the computers and accounts in the app first,
  then uninstall.
- **Lock screen**: by default Android may show notification content on the
  lock screen. ZCode Pocket notifications contain the task title and up to
  60 characters of the latest assistant reply; the optional foreground
  connection notification also shows the name of the running task. To hide
  this, enable "hide sensitive notification content" (or disable lock-screen
  notifications) for ZCode Pocket in system settings.
- **Local caches are plain JSON**: task and usage snapshots, conversation
  caches and the notification ledger live as plain JSON inside the app's
  private storage (never in cloud backups, and not readable by other apps on
  a non-rooted device). You can clear them anytime from
  Settings → About ZCode Pocket → "Clear local cache"; drafts, queued
  messages, accounts and settings are not affected.


### In-app updates and network access

"Software update" and the "In-app updates" switch live under
Settings → About ZCode Pocket (Android only; hidden on iOS). On startup
(throttled to once every 24 hours) or when you tap "Software update"
manually, the app queries the GitHub Releases API (`api.github.com`) to
check for a newer version. The "In-app updates" switch is on by default;
turning it off disables in-app downloads and install-permission requests
(the app still notifies you when a newer release is available so you can
download it manually). When enabled, tapping "Update now" fetches the APK
from `github.com` and its download domains (falling back to a public
mirror), verifies it against the officially published SHA-256 before
anything is installed, and requests the system "allow this app to install
apps" grant only at that time. Beyond that, the app talks to a third-party
service only when you configure it yourself: external plan quota queries
go directly to the providers you add (with your own API keys), and
optional transcript polishing goes to the LLM provider you chose in
settings.

## Known limitations

Each of these is also tracked as a `known-limitation` issue with its current
status and workaround.

- Narrow screens (short edge <600dp) stay portrait-locked; wide screens and
  foldables unfolded (≥600dp) follow system rotation (dual-pane layout:
  task list + conversation); the large-tablet layout is still being
  polished.
- Conversation-generated files have no general byte channel (protocol
  boundary): a PDF referenced in an assistant reply previews in-app
  directly (≤16MB, read in chunks from the current computer only when you
  tap it); newly created HTML/plain-text files (Markdown/CSV/JSON/code)
  preview and share locally; after the one-tap "Collect artifacts" command
  publishes them as workflow artifacts, images and PDFs (≤16MB) preview
  in-app and share, and other binaries can be downloaded. Video and Office
  attachments cannot be previewed on the phone and point you to the
  desktop instead.
- QR pairing is routed per device: most Android devices get a live camera
  preview by default and return from pairing without a screen rebuild; a
  few affected ROMs stay on the defensive static-viewfinder + rebuild path,
  with a one-tap toggle on the scan screen to switch modes.
- The app disconnects about 90 seconds after backgrounding (battery by
  design); you don't get real-time task-completion notifications in the
  background unless "approval alerts" is enabled.
- "Approval alerts" keeps a background connection for real-time alerts, with
  correspondingly higher battery use.
- Off-peak (idle-time) tasks cannot be edited from the phone — the remote
  protocol only exposes create/list; edit them on the desktop.
- One terminal per running desktop instance: connecting a second
  phone/account to the same instance kicks the previous connection (different
  desktops run in parallel fine); for two accounts on one machine, run two
  desktop instances with isolated data roots, or time-share by switching
  accounts.
- The prebuilt APK and your own build have different signatures; switching
  between them requires uninstalling, which erases local data (no cloud
  backup).
- Voice input in the public build ships no bundled speech engine and depends
  on the device's system recognition service (Android `SpeechRecognizer`, see
  [Voice input](#voice-input); Apple speech recognition on iOS, see
  [iOS](#ios)); there is no in-app fallback on devices without a working
  service.
- Not applicable to HarmonyOS NEXT (Android APK).
- Verified mainly on mainstream Android and foldable devices; other devices
  are welcome to open issues.

The experimental iOS build has its own limits (see [iOS](#ios)): no live
background notifications, no in-app updates (download the IPA and re-sign),
iPhone and portrait only, free Apple ID signatures expire after 7 days, and
login data after re-signing with a different Apple ID is unverified.

## Maintenance

Maintained by [@JZYLukis](https://github.com/JZYLukis) — a solo maintainer,
best effort. The primary target is the desktop version the maintainer
currently runs; other desktop versions are supported on a best-effort basis.
Key design trade-offs and their costs are recorded in
[docs/decisions.md](docs/decisions.md) — check it before reporting something
that might be intended behavior. See [CHANGELOG.md](CHANGELOG.md) for release
notes. Please open an issue for problems and feedback.

## License

Apache License 2.0 (see LICENSE). Transport-layer modules under
`app/lib/transport/` were initially ported from
[zemote](https://github.com/HumanAILoop/zemote) (MIT) and have since been
rewritten and hardened against the official open-source implementation — see
[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) for the attribution details
and the full MIT text.
