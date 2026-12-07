# Project status

Updated 2026-11-01. Eratic is a native Mac/iPad/iPhone app and an independent static web companion. This file tracks current capabilities, verification, next steps and open decisions. Historical ledgers and research are archived locally; the [contract](../contract/README.md), [architecture](../ARCHITECTURE.md), [design](../DESIGN.md) and [ADRs](adr/README.md) remain authoritative.

## Implemented

Public positioning focuses on user-curated decks and their linked QR codes. Original HITSTER-card support and official-app compatibility are not advertised features or public roadmap commitments. Existing supplied-URL fields remain technical capabilities, with no automatic catalogue lookup. See [ADR 0013](adr/0013-public-card-support-positioning.md).

- **Decks:** strict import/export of deck versions 1 and 2, stable card IDs, source-backed year curation, optional clip starts, difficulty and related recordings. Both cores run the same contract cases.
- **QR routes:** explicit direct-provider links or supplied official mappings labelled unverified. A provider-independent Eratic route is implemented but unavailable until a card domain is configured. No official-app arbitrary-song compatibility has been demonstrated.
- **Games:** all [nine modes](game-modes.md), with their supported Name It, Stakes, Kids and Sudden Death modifiers, plus Higher or Lower for everyone (lives) and closer-year draws, and a Snippet Ladder buzzer ([ADR 0017](adr/0017-everyone-calls-closer-draws-buzzer-and-relation-suggestions.md)).
  - Session action logs and deck snapshots support saved games and replay; scores come from the cores.
  - Play UX (both apps, 2026-10-11): undo of the last entry before a reveal, slot select-then-confirm on timelines, private Ladder year entry, all-at-once entry for Bullseye and Era Sort, tap-in-order Lineup, preview snippets for Lineup and Original or Imposter, one-tap *Next card*, "Still to answer", staggered reveal with a leader line, card-by-card recap, per-deck personal bests, remembered roster, and linked-recording suggestions in the deck editor. See DESIGN.md.
- **Game-modes pass (2026-10-17):** an audit of all nine modes on both platforms (84 findings: 1 P1, 30 P2, 53 P3) fixed 82 of them and left 2 as designed. Snippet Ladder plays per card without an exact clip and lets a wrong lock be undone after later steps. Setup says how many rounds a deck holds, and a used-up deck ends with *Show results*. *Skip card* asks first, and the web host screen has *Play home*. The native scoreboard and keyboard work on phones, and the Higher or Lower reference year and the Timeline progress lines are larger. Original or Imposter draws the next pair apart from the last one ([ADR 0018](adr/0018-imposter-pair-order.md)). The contract gained 47 cases for existing behaviour.
- **Scanning:** AVFoundation/Vision on Apple; BarcodeDetector or jsQR on the web. Scanning selects cards in the loaded deck and does not open arbitrary URLs. With no print output yet, Setup tells hosts to scan a card's direct-link QR from the Deck tab.
- **Playback adapters:** Spotify, Apple Music and manual playback are selectable without credentials or developer configuration.
  - Native links prefer installed music apps; ordinary provider selection reuses existing Eratic authorization or falls back to QR/song links. Native MusicKit uses the device's subscription after system permission. Interactive authorization for timed playback is optional and requires developer setup for Spotify/web MusicKit.
  - Unknown accounts are not labelled Spotify Free.
  - Without exact clips, Lineup uses titles, Snippet Ladder uses timed preview snippets when available, and Original or Imposter is played by hand from the song backup.
  - Single-card stages also offer on-demand Spotify and Apple Music previews without app credentials. Both have hidden playback with host transport controls; Apple uses the public preview file and offers a revealed embed if that fails or is unavailable.
  - Failed attempts stop and retain retry/fallback controls; late callbacks cannot restart them. Native Apple startup and buffering have bounded waits. QR/app links remain available. Previews do not qualify as exact clips.
  - Live subscription/device behavior remains unverified. See [ADR 0014](adr/0014-app-first-playback.md).
- **Song backup:** every mode shows each card's QR and hidden preview (Spotify/Apple Music) whatever the provider or tier, collapsed behind a disclosure when clips are exact.
  - All nine modes start without exact clips: Snippet Ladder plays each step as a self-stopping snippet of the hidden preview (by hand only when no preview exists), and Original or Imposter is played by hand.
  - A game started without *Use playback* runs as Play it yourself.
  - A silent Spotify autoplay is retried once, then falls back to *Play*. Snippet startup blocks repeated presses; hosts can stop a snippet, and opening the answer stops playback before scoring.
  - Preview failures retain a specific explanation alongside manual fallback: on the web the message names the cause (offline, Apple rate limit, an unanswered lookup or a player blocked by a content filter, or no start in time), and the Apple app reports a build without the MusicKit service as not set up rather than as a connection problem.
- **Sessions:** a reload on the web brings back finished results the host had not left ("Results waiting"), as relaunch does on Apple. New games are written as session version 2, whose Snippet Ladder steps are at most 30 s (default 1·5·10·20·30 s); version 1 games and files stay readable under their old rules ([ADR 0016](adr/0016-session-v2-ladder-step-cap.md)).
- **Storage:** web decks and games persist locally with unreadable-value quarantine; native games persist in Application Support and deck edits require export. No backend or cross-device synchronization.
- **Bug reports:** both apps show their build and offer *Copy diagnostics* (build, browser/system version, recent problems shown to the user); nothing is sent. The web build is `package.json` version plus commit; Apple uses `MARKETING_VERSION`/`CURRENT_PROJECT_VERSION`. Apple also writes those problems to the system log under the bundle identifier (`script/build_and_run.sh --telemetry`).
- **Presentation:** nine era styles, sourced from `design/eras.json`, with scoring boundaries in `contract/eras.json`. QR codes remain black on white.
- **Playlist candidates:** both cores parse playlist references, normalize provider pages, report review issues and promote candidates only with a curated year and source. Shared fixtures cover these rules. No live retrieval or review screens yet.

## Verification

Local verification through 2026-10-17 with macOS 27, Node 26.10 and Xcode Swift 6.4:

| Check | Result |
| --- | --- |
| `make web-check` | Exit 0 (2026-10-17, after the game-modes pass): 2095 tests in 36 files, TypeScript and production build |
| `make core-test` | Exit 0 (2026-10-17): actual `swift test`, 104 tests, 0 failures, running 347 replay, 117 session-file and all primitive cases (including `nextImposterPair`). Run outside the sandbox with per-run approval |
| `make apple-build` | Exit 0 (2026-10-17): actual `xcodegen` plus unsigned macOS and generic iOS Simulator builds after the game-modes pass (CoreSimulator out-of-date warning; simulators unavailable). The native UI changes of the pass have not been run in the app yet |
| `make apple-preview-test` | Exit 0 (rerun 2026-10-12 after the Play UX changes): 13 native Apple preview scenarios (recovery and snippets) against the actual player source and AVFoundation with controlled inputs; lookup/start/stall expiry, pause/restart/seek races, stale callbacks, retry, disposal and deinit. Apple CI now runs this harness. Five web-suite tests execute the actual native Spotify bridge script. These checks do not verify audible playback. |
| Production CSP | Browser startup passes; standalone schema validators require no runtime code evaluation |
| Native Mac smoke check | Fresh build on 2026-10-12: Bullseye all-at-once entry → undo → corrected lock → reveal → results → Play again; unseen final reveal restored after relaunch. Fixed the inherited entry scroll position hiding the answer year and the ruler’s final band overflowing. Retested with 1850/2100 guesses: answer visible on reveal, bands and markers contained. No audio in this check |
| Browser smoke checks | Chrome at 1440×1000 and 390×844: Bullseye (including reload/resume), Timeline, Era Sort, Higher or Lower, Relay, Lineup by name and five-round Daily Eratic through results |
| Manual-play QR | Chrome at 1440×1000 and 390×844: Play it yourself → Bullseye → draw shows a QR; its rendered SVG rasterized at 180 px decodes to the current song link. Reload/resume and final results pass; scan-caption contrast corrected. Apple QR implementation compiles for macOS and iOS; native QR scanning/rendering not checked. |
| Provider selection without credentials | Chrome at 1440×1000 and 390×844: Spotify, Apple Music and manual each reach Bullseye results, including reload/resume, with no provider network requests. Each QR decodes to the selected provider's supplied URL. Unit tests cover authorization reuse, explicit sign-in, Free fallback and stale-tier clearing after connect failure. Updated macOS/iOS app builds pass; installed-app routing and live subscriptions still need device checks. |
| Embedded previews | Chrome production build at 1440×1000 and 390×1000: signed-out Spotify (manual and selected-provider routes) and Apple Music play real audio, stop/replay, hide metadata and remove frames on reveal. Six scenarios pass with no console/page errors or horizontal overflow. Loading starts only on request. A blocked-load test retains the QR, recovers via Retry and unloads audio before external app-link playback. A native macOS WebKit probe using the app's Spotify HTML reports ready → starting → playing → disposal; both native targets build. Full native UI, native Apple audio and iOS audio remain unverified. Hidden transport (2026-10-11, one *Play preview*, then Play/Pause, Back 10 s, Restart and a position slider; Apple via the iTunes Lookup preview file) passes in Chrome against the production build at 1440×1000 and 390×1000 for signed-out Spotify and Apple Music: real audio advances, Pause holds, seeking to 0:20 resumes there, Back 10 s and Restart move the position, no song text appears on the host screen, reveal removes the preview, no console errors or overflow. Native playback of the new controls is unverified. |
| Snippet Ladder preview controls | Chrome production build at 1440×1000 and 390×1000, signed-out Spotify and Apple Music: Play 1 s → self-stop → replay → More time → Stop snippet → lock → Show answer → Score card passes. Media advances and pauses; opening the answer removes the Spotify frame / pauses Apple audio. Song metadata stays hidden before the answer; no app errors, overlays or page overflow. Spotify emits its provider iframe allow/allowfullscreen warning. First-step stopped media positions were about 1.005–1.007 s (Spotify) and 0.950–0.951 s (Apple); these samples do not measure audible timing accuracy. |
| Play UX acceptance (2026-10-12) | Production Chrome at 1440×1000 and 390×844: 12 scenarios covering Bullseye and Era Sort all-at-once entry, undo, reload/resume and results; Higher or Lower everyone/lives/closer with elimination; Lineup tap ordering; Timeline select/confirm and one-tap next card; recording suggestion Link persisted to the deck. Page identity, meaningful content, no error overlay, no console errors/warnings, and no page-wide horizontal overflow passed; screenshots inspected. Browser plugin unavailable; installed Playwright used with isolated fictional decks |
| Browser accessibility/layout sample | Timeline arrow/Enter selection, era-grid arrow selection, Lineup reorder controls, reveal-heading focus, Reduce Motion, no console errors, error overlay or horizontal overflow in the tested flows |

These are focused checks, not exhaustive acceptance. Still unverified:

- Remaining Play UX/ADR 0017 rendering checks: Lineup/Imposter snippet playback and Spotify silent-start fallback, broader native modes and deck-editor suggestions, plus iPhone/iPad UI. The Chrome checks above used Reduce Motion; native Bullseye’s staggered reveal was inspected. Builds pass for both Apple targets.

- Authorized Spotify/Apple Music playback, regional/catalogue availability, native end-to-end embed audio and the 150 ms clip-timing target. Browser embed playback has separate focused evidence above; it does not validate timed adapters or device subscriptions.
- Rendered exact/manual-fallback Snippet Ladder and Original or Imposter, song backups outside the tested browser flows, whether the Spotify autoplay retry fixes the silent first start in Safari and WebKit, and accurate audible timing of Ladder preview snippets across songs/devices (Spotify position reports are coarse); wider modifier/keyboard coverage, VoiceOver, Dynamic Type and mobile Safari.
- Native iPhone/iPad rendering: builds pass; simulator UI checks were explicitly skipped in the latest acceptance pass. The game-modes pass's native UI changes (scoreboard grid, keyboard Done, Timeline scrolling, Ladder steps picker, first-to-name snippet, unreadable-game export) are built but not yet exercised in the app.
- The game-modes pass was not played in a browser (the agent sandbox can't launch one). Its web behaviour is covered by jsdom tests and headless controller playthroughs only; the browser playtests are pending.
- Physical cameras/printed cards, physical devices, signing and release packaging.
- Coverage beyond the current [GitHub CI checks](https://github.com/sebastianspicker/eratic/actions/workflows/check.yml); the current workflow status is available there.

## Next work

1. Run the game-modes pass's manual checks (browser playtests of every mode at 2 and 4+ players on desktop and phone widths, then native Mac/iPhone checks); then continue focused rendered acceptance for Lineup/Imposter snippet playback, broader native modes and recording suggestions, and iPad/iPhone UI. The actual core suite, both Apple builds, 12 desktop/phone Chrome scenarios and native Bullseye acceptance now pass (2026-10-12).
2. Build playlist review screens in both apps, initially using local fixture pages. Show review issues and proposed years; require a curated year and source before promotion. Re-import must preserve existing cards and IDs.
3. Decide whether candidate lists are transient or persisted. Persistence requires a storage key/quarantine and a strict Swift candidate decoder; synthesized `Candidate` decoding currently does not enforce every schema constraint.
4. Validate live provider access, authorization and intended-use terms before implementing fetchers. The Spotify playlist-items documentation currently restricts access to owned/collaborated playlists; confirm account behavior before promising arbitrary public-playlist import. See [playlist design](playlist-import.md).
5. Add a print-layout model with duplex ordering, margins, trim marks, an alignment sheet and an answer key, then native PDF and browser print output.

## Open decisions

| Decision | Current state |
| --- | --- |
| Eratic card domain | Route implemented; no domain configured. The Pages demo URL is not an official-card mapping or a card resolver. |
| Multi-device play | Out of scope; one host device per game |
| Provider registration and suitability | Adapters implemented; live accounts, credentials and production-use suitability remain unverified |
| Web Apple Music authorization | Optional build-time developer token, minted offline; no signing key in browser assets. A future token service is undecided. |
| Native deck autosave | Explicit export today, with an unsaved-edits marker and confirmations before import and Mac quit; iOS cannot ask before the system ends the app. Document-based autosave is undecided |
| Accessibility variant | The original Snippet Ladder proposal included an untimed variant. Its intended behavior and acceptance still need definition; it is not claimed as a separate implemented mode. |
| Print defaults | Card/page sizes, duplex convention and calibration need an implemented test sheet |
| Licence and release identity | Own code under the MIT License ([ADR 0015](adr/0015-mit-licence.md)). The Apple targets carry version 0.1.0 (build 1), the export-compliance key and all four iPad orientations. Trademark, production bundle IDs, signing team, app icon and native distribution remain unresolved. |

## Public demo

[Source repository](https://github.com/sebastianspicker/eratic) and [GitHub Pages demo](https://sebastianspicker.github.io/eratic/) are public. The Pages workflow deployed successfully, and the live site passed the same twelve desktop/phone smoke scenarios for Timeline, Era Sort, Higher or Lower, Relay, Lineup by name and Daily Eratic. The first hosted Apple CI run exposed a compiler-sensitive array concatenation; explicit appends preserve the standings order and pass all 94 local Swift tests. See [Checks](https://github.com/sebastianspicker/eratic/actions/workflows/check.yml) for hosted verification. The demo uses fictional sample data and has no provider credentials. Account-free editing and manual game hosting remain usable. Do not upload local research, private decks, exports or credentials; publication boundaries are recorded in [ADR 0012](adr/0012-public-repository-and-private-archive.md).


## Maintenance verification (2026-11-01)

The dependency graph now resolves fast-uri 3.1.9 and Undici 7.30.1, clearing
the two current npm advisory groups without changing direct package versions.
fast-uri is used while generating validators from the repository schemas;
Undici is a development dependency of the jsdom test environment. This does
not imply those advisory paths were exploitable in the deployed browser app.

General web and Apple CI is automatic for Dependabot-authored PRs and otherwise
manual. Dependency auditing remains automatic; Pages publishing requires a
manual run on `main`. The current GitHub alert endpoints were unavailable for
Dependabot and CodeQL during review, so a clean npm audit is not a claim of
complete GitHub security coverage. Live-provider, device and signing limits
above remain in effect.

Local checks for this maintenance pass passed on Node 22.23.4/npm 11.17:
2,095 web tests, generated validators, typechecking and the production build;
104 Swift core tests, the native preview harness, and unsigned macOS and generic
iOS Simulator builds. No app launch, music-account access or physical-device
qualification was performed. The production build still reports its existing
large-chunk advisory; no size limit was relaxed.

## Audit fixes (2026-11-01)

A whole-repository audit found 15 items. Thirteen are fixed in both apps where
they apply; the playlist-candidate code is kept for the planned playlist tool,
and the round label on the final reveal stays as designed (GAME_MODES_AUDIT
HOST-08).

- **Playback:** a temporary Spotify error (429 or 5xx) during token refresh no
  longer signs the user out; only 400/401 do. A timed clip that is stopped,
  revealed or skipped while its track is still loading no longer starts
  afterwards, and a second Play is ignored while one is starting. On the web,
  drawing a card stops an unscored audio-only clip. On Apple, a clip cancelled
  while starting is stopped once the provider answers.
- **Saved data:** a game's deck copy from an earlier game can no longer be
  matched to a new game after a failed write. The web saves a long game about
  twice as fast (a 2,178-action game: about 58 ms to 29 ms per save on a Mac).
  Daily Eratic remembers each deck played on the same day (one streak per
  device; older records stay readable).
- **Smaller fixes:** the Apple clip-start field accepts 0–3600 s instead of
  crashing on huge values; Space on the Snippet Ladder song backup opens it
  instead of playing a step (web); Timeline is offered for a 2-card deck; a
  resumed game drops an old storage warning; a 429 without `Retry-After` waits
  1 s; dead code removed.

Checks: `make web-check` 2,105 tests, type check and build; EraticCore 104
tests; app sources type-checked for macOS and the iOS Simulator;
`make apple-preview-test` 13 scenarios. Inside the agent sandbox, SwiftPM and
`swiftc` need `--disable-sandbox` / `-disable-sandbox` (they cannot nest their
own sandbox); the OS sandbox stays on. Not run: `make apple-build`, the
changed flows in a browser or the Apple app, live provider accounts and
devices.
