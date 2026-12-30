# Changelog

Every release of Holm, newest first. The format follows [Keep a Changelog](https://keepachangelog.com), and
versions follow [Semantic Versioning](https://semver.org). Downloads are on the
[releases page](https://github.com/IndraTensei/holm/releases).

## [Unreleased]

### Fixed

- **Claude Code stays quiet while Holm is closed.** Holm's hooks made Claude Code show `hook failed: connect
  ECONNREFUSED 127.0.0.1:47821` after every event whenever Holm wasn't running. New connections use a curl hook
  that does nothing when Holm is closed. Already connected? Choose **Switch** in Settings → Agents.
  ([#48](https://github.com/IndraTensei/holm/issues/48))
- **Uninstalling Holm removes its Claude Code hooks**, from Settings → About or from Windows Settings. Updates
  keep them. ([#48](https://github.com/IndraTensei/holm/issues/48))

## [0.1.7] - 2026-11-18

### Added

- **Type your own answer to Claude's questions.** The question card has a box under the options: type an
  answer and press Enter or Send, or add it to the picks of a question that allows several answers. No need
  to switch to the terminal when none of the options fit.
- **Answer questions in Holm** (Settings → Agents, on by default). Turn it off to keep answering Claude Code's
  questions in the terminal or VS Code: the island then only tells you that Claude is waiting for an answer,
  with the question, and permission requests and plans still come to the island.
- **Graphics on the System page.** Next to the processor and memory, a Graphics row shows how busy your GPU is,
  with the same sparkline, and how much of its memory is in use (shared memory for built-in graphics, the
  card's own for a graphics card). PCs with two GPUs get a row for each. The figures are the ones Task Manager
  shows, and they are only read while the System page is open. ([#40](https://github.com/IndraTensei/holm/pull/40))
- **Themes with a look of their own.** Each of the 15 themes now has its own light and texture, glow, play
  button and bar, and a way of moving when the island opens: Synthwave glows neon over faint scanlines, Nord
  carries an aurora, Editorial sits in candlelight on paper grain, Sakura is soft and round. All of it is
  static paint, so the island costs the same CPU as before, resting or busy.
  ([#41](https://github.com/IndraTensei/holm/pull/41))

### Fixed

- **The Agents page fits the island.** With an approval waiting, a long log and plan usage on two rows (Claude
  and Codex together), the page ran past the bottom of the island and cut the usage meters in half. The open
  island now keeps to the space it has: the sessions and their log shrink and scroll, and the usage meters and
  the rounded bottom edge always show. ([#43](https://github.com/IndraTensei/holm/issues/43))
- **Claude's questions are answered in the island.** When Claude Code asks a multiple-choice question
  (AskUserQuestion), the island shows the question and its options instead of an Allow/Deny card with raw
  JSON. Pick an option and Claude goes on; questions that allow several answers get checkboxes and Send, and
  several questions are asked one after another. "In terminal" hands the question back to Claude Code, where
  you can also type your own answer. ([#37](https://github.com/IndraTensei/holm/issues/37))
- **Plans can be started from the island.** A plan Claude proposes (ExitPlanMode) shows the plan itself with
  Start and Keep planning; Start now really starts it, where before Allow had no effect.

## [0.1.6] - 2026-11-09

### Added

- **Game logos.** The intro that plays when a game starts leads with the game's own logo, large, lit by a
  glow in its own colours, and takes its colour from it. Holm finds the logo where the game's launcher left it
  in Windows' list of installed programs (Riot, Steam, EA, Ubisoft, Battle.net and ordinary installers all
  register one), so games whose anti-cheat hides them, like Valorant, get their real logo too; otherwise it
  reads the exe's icon. Nothing is downloaded. A game with neither gets a monogram tile in its colour ("GV",
  "R2"), and the end-of-game card shows the same mark. No more stock gamepad icon.

### Changed

- Settings: Games has Holm's own reticle icon in the sidebar instead of the stock gamepad.
- The README is rewritten as a friendlier tour with screenshots, a centred demo, and the technical detail
  folded away.

### Fixed

- **A focus timer you start stays in sight.** It used to come after playing music and a working agent, so with
  both going it didn't show on the resting island at all. Now the timer takes the island while it runs or is
  paused, music or your agent sits in the bubble beside it, and as a thin line the island fills up with the
  timer's progress.
- Updating on a slow connection no longer fails: the installer download had the same 15-second limit as every
  other request, which a 2 MB file can need more than on a slow line. It now has 10 minutes.
- The installer left in the temp folder after an update is now deleted shortly after Holm restarts. It was
  still in use when Holm started, so it stayed until the next start.
- After the first chime (an agent finishing, a timer ending), Holm kept the sound output open for the rest of
  the session, which keeps a WebView2 audio process and an audio stream running. It now closes them two
  seconds after each chime.

### Security

- Updates check the downloaded installer against the SHA-256 that GitHub publishes for the release file, and
  don't run it if they differ (as well as the size and file type checks).

## [0.1.5] - 2026-11-09

### Added

- **Updates in Settings → About**: check for a new version, see what's new, and update in one click (the
  installer downloads, runs with a progress window and opens Holm again). Holm checks once a day and says when
  a new version is out; the portable exe links to the download instead. Turn the daily check off there.
- **Uninstall in Settings → About**: opens Holm's uninstaller, which asks whether to delete settings too.
  The portable copy explains how to remove it and opens its settings folder.
- Clicking the "new version" note on the island opens Settings → About with the Update button ready.

### Changed

- The version shown in Settings → About comes from the build, so releases no longer need it edited.

## [0.1.4] - 2026-11-09

### Changed

- Make way reacts only up close: within 40 px either side or 48 px below the island (was 160 px and
  120 px), so it no longer steps aside while the pointer is elsewhere near the top of the screen.

## [0.1.3] - 2026-11-09

### Fixed

- Make way no longer flickers between the full island and the line with the pointer resting just below it:
  the near zone is measured from the full island, reaches further once near, and needs the pointer away for
  250 ms before the island comes back.

### Added

- Contributor guide, code of conduct, security policy, issue and pull request templates.
- Dependency updates arrive as one combined pull request a quarter.
- Tracking issues for the macOS (#10) and Linux (#11) versions.

### Changed

- The release build keeps the NSIS tools it downloads and retries bundling once, so one network hiccup no
  longer fails a release.

## [0.1.2] - 2026-11-09

### Added

- **Make way**, the new default for Settings → General → Over a maximized window: the full island over a
  maximized app, dropping to a thin line while the pointer is near it and coming back when it moves off.
- A link to [holm.indratensei.me](https://holm.indratensei.me) in Settings → About.
- A Supported systems table in the README.

## [0.1.1] - 2026-11-09

### Fixed

- The last word of a lyric line in the resting island no longer fades out when the line fits.
- A lyric line too long for the island slides once to its end instead of starting a slow slide it never
  finished.

### Changed

- Lyrics in the resting island move on with one timer per line instead of a 4 Hz clock, and keep one width for
  the whole song instead of resizing on every line.
- Settings → About explains the "Microsoft Edge WebView2" processes in Task Manager.

## [0.1.0] - 2026-11-09

The first release.

### Added

- Music from Spotify, browsers and any player in the Windows media card: cover, synced lyrics, seek, shuffle,
  repeat, the playing app's own volume and an accent colour from the album art. Likes and exact progress with
  Pear Desktop.
- Claude Code: live activity per session, Allow or Deny from the island, a chime when a task finishes, and
  plan limits as a ring.
- Harnesses: the AI coding agents on the PC, which are running and what each used today.
- Games: an intro when a game starts, out of the way while playing, missed agent news afterwards.
- Shelf, clipboard history, quick note, focus timer, weather, Wi-Fi and Bluetooth toggles, system readings.
- Notch, Pill and Line shapes, 15 themes plus your own, 13 typefaces, three motion styles.
- An installer with an options page (start with Windows, Start menu and desktop shortcuts) and a portable exe.

[Unreleased]: https://github.com/IndraTensei/holm/compare/v0.1.7...HEAD
[0.1.7]: https://github.com/IndraTensei/holm/compare/v0.1.6...v0.1.7
[0.1.6]: https://github.com/IndraTensei/holm/compare/v0.1.5...v0.1.6
[0.1.5]: https://github.com/IndraTensei/holm/compare/v0.1.4...v0.1.5
[0.1.4]: https://github.com/IndraTensei/holm/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/IndraTensei/holm/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/IndraTensei/holm/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/IndraTensei/holm/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/IndraTensei/holm/releases/tag/v0.1.0
