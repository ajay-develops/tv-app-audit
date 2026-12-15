# Consumer TV apps: Samsung and LG standards

What Samsung and LG require of a TV web app, from their own developer sites, read on **2026-12-16**. Each rule has an ID so audit findings can cite it. For commercial displays, see [signage.md](signage.md).

- **M** = mandatory: the source says it is required, or it is a QA test case. **R** = recommended.
- Links are relative to `S` = https://developer.samsung.com/smarttv and `L` = https://webostv.developer.lge.com.
- Both sites change. Before a submission, reopen the pages marked ★.

## 1. Where the two stores differ

| Topic | Samsung | LG |
|---|---|---|
| Back on the main screen | The app's **own HTML pop-up** must ask; exit only on Yes. Samsung reviewers reject apps without it. | **Home** on webOS 23 to 25 (mandatory). Hand Back to the TV; no app-drawn pop-up. |
| Exit call | `tizen.application.getCurrentApplication().exit()` | `platformBack()`; `window.close()` only as a fallback |
| Network loss | Pop-up is mandatory, also during playback | No separate test case; QA tests different network speeds and wired/wireless |
| Screensaver | App must switch it off while playing and on when paused or stopped | TV handles full-screen video; `screenSaverProperties` only for special cases |
| Pointer | Remote first; mouse/touch guidance exists | Magic Remote pointer **and** wheel are tested |
| Store document | App UI Description (official template) | Self-checklist + UX scenario (latest versions) |

### Where the official pages contradict each other

1. **LG Back on the main screen.** The [Back Button guide](https://webostv.developer.lge.com/develop/guides/back-button) says webOS 6.0+ shows an exit pop-up and 5.0 or lower opens Home. The [App Self Checklist](https://webostv.developer.lge.com/distribute/app-self-checklist) says Back must show Home on webOS 23 to 25. Safest choice: call the TV's own `platformBack()` (`webOS.platformBack()`, which wraps `webOSSystem`/`PalmSystem.platformBack()`), so the TV decides. **What each version really shows has to be checked on a TV**; if QA objects, ask in Seller Lounge → 1:1 Q&A.
2. **Samsung Back on the main screen.** The [termination guide](https://developer.samsung.com/smarttv/develop/guides/fundamentals/terminating-applications.html) requires the pop-up; test case CO-US-05 and the [input guide](https://developer.samsung.com/smarttv/design/input-methods.html) say Return closes the app. A reviewer enforced the pop-up in December 2026, so use it. Exception: if Smart Hub Preview deep links are ever added, Return on the home page after a deep link must exit **without** a pop-up.

### How to read some rules

- **Main screen** = the screen where Back leaves the app. If Back first moves focus (say, to a side menu), name that in the report.
- **S-10:** check each API used against its privilege on its API reference page. Often missed: `webapis.network` needs `network.public`, `webapis.productinfo` needs `productinfo`, `tizen.tvinputdevice` needs `tv.inputdevice`.
- **S-24:** any clear "nothing found" wording passes.
- **S-51:** where a protocol puts logins in stream URLs (Xtream, some M3U), that can't be avoided, but mask the URLs wherever they are shown or logged.
- **L-04:** LG's scan goes by variable name, so a harmless match (test data, a counter called `token`) is still a finding. Rename it.

## 2. Samsung

### Mandatory features and behaviour

| ID | | Rule | Source |
|---|---|---|---|
| S-01 | M | No errors, crashes or freezes; still responsive after a long run | S/develop/development-checklist/mandatory-features.html ★ |
| S-02 | M | Return: previous page from a sub-page; on the home page the app's own HTML exit pop-up. Return also closes any open pop-up. | S/develop/guides/fundamentals/terminating-applications.html ★ |
| S-03 | M | Exit key (long Return) closes the app at once. Don't register it, don't show a pop-up. | S/develop/faq/user-interaction.html |
| S-04 | M | Network lost: a pop-up says so, also during playback. Stop network work, go back a page, and recover when it reconnects (the message goes away by itself). Uses `webapis.network.addNetworkStateChangeListener`. | S/develop/guides/fundamentals/checking-network-status.html ★ |
| S-05 | M | HTTP and server failures: a clear message with what to do or who to contact | same |
| S-06 | M | `webapis.appcommon.setScreenSaver`: OFF when playback starts or resumes, ON when it pauses or stops | S/develop/guides/fundamentals/setting-screensaver.html ★ |
| S-07 | M | Multitasking: when hidden during playback, behave as if Return was pressed (stop, previous page) or restore correctly. On resume, check the network and expired sessions. Timers pause while hidden. | S/develop/guides/fundamentals/multitasking.html ★ |
| S-08 | M | Launch takes at most 10 s; 5 s is the target. A loading indicator shows while waiting; the app responds within 30 s. | mandatory-features, common.html |
| S-09 | M | Uninstalling removes all user data, logins included | mandatory-features, account.html |
| S-10 | M | Every privileged API used is declared in `config.xml`, and nothing is declared that isn't used | S/develop/development-checklist/common.html (CO-IN), launch checklist |
| S-11 | M | Subtitles, if offered, stay in sync, and pause and resume with the video | S/develop/development-checklist/video.html |

### QA test cases

Full lists: [Common](https://developer.samsung.com/smarttv/develop/development-checklist/common.html) ★, [Video](https://developer.samsung.com/smarttv/develop/development-checklist/video.html) ★, [Account](https://developer.samsung.com/smarttv/develop/development-checklist/account.html) ★.

| ID | | What the tester does | Cases |
|---|---|---|---|
| S-20 | M | Turns the TV off while loading and while playing, then relaunches | CO-GE-06, 08 |
| S-21 | M | Presses every key on every screen, undefined ones too, and Return or Stop while loading | CO-US-01…07 |
| S-22 | M | Checks focus: never lost, never in two places, everything reachable, layout doesn't jump | CO-UI |
| S-23 | M | Looks for scroll bars on overflowing lists, replacement images for missing thumbnails, broken special characters | CO-UI |
| S-24 | M | Searches with empty, no-result and normal text. "No search results" must appear. | CO-SE-01, 02 |
| S-25 | M | Types with the on-screen and a USB keyboard; looks for text overflowing the field | CO-KI-01…10 |
| S-26 | M | Volume and mute keys work everywhere | CO-SO-01…07 |
| S-27 | M | Sends the app to the background and returns, during playback and after a network drop | CO-MT-01…04 |
| S-28 | M | Plays video: indicator disappears when playback starts; picture and sound; another video can be chosen; videos in all categories play | VI-GP-01, 04, 06 |
| S-29 | M | Plays an audio-only or unsupported-picture stream: a replacement image shows | VI-GP-03 |
| S-30 | M | Resume continues from where it stopped | VI-GP-05 |
| S-31 | M | Pauses until the screensaver starts, then plays again | VI-GP-08 |
| S-32 | M | Checks current, remaining and total time, and that the progress bar starts at zero | VI-GP-09, 10 |
| S-33 | M | Presses play, pause, stop, FF and REW while loading, repeatedly, and during seeking. No freeze, no restart, no endless buffering. | VI-PC-01…06 |
| S-34 | M | Lets a video finish: the app returns to the previous menu | VI-SM-03 |
| S-35 | M | Enters a wrong login: clear error and another try. Stays logged in or asks again, as designed. | AC-UL-01…04 |
| S-36 | M | Wrong or expired activation (pairing) code: message and another try | AC-DA-01…03 |

### Design

| ID | | Rule | Source |
|---|---|---|---|
| S-40 | M | On-screen playback controls that work with the four arrows and OK | S/design/ux-checklist.html 3.1–3.3, S/design/media-player.html |
| S-41 | R | With controls hidden: Left/Right skip 10 s and show the controls; OK, Up or Down shows the controls with Play/Pause focused. Controls hide after 5 s. | media-player.html |
| S-42 | R | Focus doesn't loop in lists. It goes to the nearest item, and returning to a list restores the last item. | S/design/input-methods.html |
| S-43 | M | One clear, consistent focus style; focusable items on a grid; scroll indicator when a list is longer than a page | ux-checklist.html |
| S-44 | M | Everything works with only arrows, OK, Return and Play/Pause (the Smart Remote has few keys) | input-methods.html |
| S-45 | R | Mouse/touch: visible Back and Exit buttons, click outside closes a pop-up, arrows on horizontal lists. Or set `pointing-device-support="disable"`. | input-methods.html, configuring-tv-applications.html |
| S-46 | R | On-screen keyboard never covers the field; Next moves to the next field | S/design/text-input.html |
| S-47 | R | Voice Guide: focused elements have a name and role, and something has focus at launch | S/develop/guides/fundamentals/text-to-speech.html |

### Performance and security

| ID | | Rule | Source |
|---|---|---|---|
| S-50 | R | Little JS at launch, minified; first screen drawn before data; lazy images; class changes rather than inline styles; transforms, not top/left | S/develop/guides/application-performance-improvement/application-performance-improvement.html |
| S-51 | M | TLS for our own servers; no secrets in code, logs, URLs or error messages; passwords hidden on screen; credentials not stored in plain text; input checked; least privilege. Samsung scans submissions and can stop a release. | S/develop/guides/fundamentals/application-security.html |

### Package and submission

| ID | | Rule | Source |
|---|---|---|---|
| S-60 | M | Same Tizen ID and same **author certificate** for every update; version higher than the last, as `x.y.z` (255.255.65535 at most) | https://developer.samsung.com/tv-seller-office/checklists-for-distribution/launch-checklist.html ★ |
| S-61 | M | `<name>` equals the Seller Office title in the default language; screen-size feature declared | same |
| S-62 | M | App UI Description re-sent with **every** update, matching the app exactly: structure, use cases, every screen, remote keys, languages, working test account. Missing information is a main cause of rejection. | https://developer.samsung.com/tv-seller-office/checklists-for-distribution/application-ui-description.html ★ |
| S-63 | M | Images: logo 1920×1080 PNG with transparency and background 1920×1080, under 300 KB each; icon 512×423 PNG under 300 KB; four or more 1920×1080 JPG screenshots under 500 KB | S/design/app-icons-and-screenshots.html |
| S-64 | M | Privacy policy URL if personal data is collected; support email | launch checklist |

## 3. LG

The reviewers' workbook is `self_evaluation_checklist_5.0.xlsx` in [documents_for_app_qa.zip](https://webostv.developer.lge.com/assets/checklist/documents_for_app_qa.zip) ★ (with the UX scenario template 4.3). An older version of the form is rejected. Every row must be Pass or N/A, and a wrong answer is itself a reason for rejection. "Row" below is the number in its first sheet.

### Mandatory UX

| ID | | Rule | Source |
|---|---|---|---|
| L-01 | M | Arrows, OK and Back all work. Everything selectable works with both the arrows and the pointer + OK. | L/distribute/app-self-checklist ★ |
| L-02 | M | Back on the main screen shows Home (webOS 23 to 25), not an earlier page. Elsewhere it goes back one screen. | same, row 37 |
| L-03 | M | **Every** selectable object has a visible selection effect, without exception. Idle, focused and selected look different. | same, row 7 |
| L-04 | M | No passwords, tokens or private keys in the code or file names. The scan matches variable names containing `passwd`, `pwd`, `password`, `credential` or `token` with a literal value. | same |

### QA workbook rows

| ID | | What the tester does | Row |
|---|---|---|---|
| L-10 | M | Launches, turns off by remote and by unplugging (also during playback), relaunches | 1, 3 |
| L-11 | M | Compares the main screen with the splash, screenshots and UX scenario; text, logos and buttons inside the overscan area | 2 |
| L-12 | M | Looks for typos, cropped text (needs an ellipsis or scrolling text), missing scroll bars, misaligned items | 6 |
| L-13 | M | Video fills the screen, with no flicker or leftover image after changing screens | 5, 8, 9 |
| L-14 | M | Every button does what the UX scenario says | 10 |
| L-15 | M | No lock-up, no unexpected exit; wired and wireless | 13, 14 |
| L-16 | M | Virtual keyboard: all keys, cursor keys, voice input, special characters | 15–17 |
| L-17 | M | Sign-in: wrong and right details; stays signed in, or not, after relaunch and reboot; sign-out | 20, 21 |
| L-18 | M | Search: unclear, clear and unsupported-language words | 22 |
| L-19 | M | Adult content needs a PIN or similar, described in the UX scenario. Pornography is prohibited. | 23 |
| L-20 | M | Every key on the ordinary and the Magic Remote, unsupported keys too; pointer, OK, wheel | 26–40 |
| L-21 | M | An on-screen Back button, if there is one, does the same as the Back key | 11 |
| L-22 | M | Playback at 512 Kbps, 1, 7 and 17.5 Mbps, and over IPv6 | 43 |
| L-23 | M | Play, pause, stop, FF, REW and seek from the on-screen controls (arrows and pointer) and from remote keys, with the same result; picture and sound in sync | 45 |
| L-24 | M | Replays a finished video; real-time streams; subtitles; resume | 46–49 |
| L-25 | M | Every resolution and codec the app claims | 50, 51 |
| L-26 | M | Works after a factory reset | 53 |

### Design and platform

| ID | | Rule | Source |
|---|---|---|---|
| L-30 | R | At 1920×1080: clickable items at least 75×75 px, text at least 20 px (1280×720: 50×50 and 14 px) | app-self-checklist |
| L-31 | R | 20 px free on every edge for text, logos and selectable items | L/develop/guides/overscan |
| L-32 | R | Wheel scrolls in the wheel's direction; holding an arrow speeds up | app-self-checklist, L/develop/guides/magic-remote |
| L-33 | R | Loading always has a visual cue; never a bare black screen | app-self-checklist |
| L-34 | R | Play also pauses, and Pause also plays | app-self-checklist |
| L-35 | R | Text fields have a third of the screen height free below them; don't drop focus when the keyboard hides for voice input | L/develop/guides/virtual-keyboard |
| L-36 | M | Handle `visibilitychange`, and `webOSRelaunch` when the running app is opened again | L/develop/guides/app-lifecycle-management |
| L-37 | M | Screensaver setting fits the app. Default is right for full-screen video; type 2 is for interface shown over video for long periods. | L/develop/guides/screensaver |
| L-38 | R | No app-drawn close button: LG says apps are not allowed one, though QA row 12 treats an Exit button as optional | app-lifecycle-management |
| L-39 | M | Native HLS: no playback speeds other than 1.0; several tags unsupported; live seek from webOS 3.0 | L/develop/specifications/streaming-protocol-drm |

### Package and submission

| ID | | Rule | Source |
|---|---|---|---|
| L-50 | M | `appinfo.json`: id, title (20 characters at most), type, main, version (higher each time), icon 80×80, largeIcon 130×130, splashBackground 1920×1080 PNG that isn't black, iconColor (the resources page says required, the appinfo page says optional with white as default: set it). appDescription, if used, 60 characters at most. | L/develop/references/appinfo-json, L/develop/getting-started/app-resources |
| L-51 | M | Paths relative to `index.html` | app-resources |
| L-52 | M | Store icon 400×400, square, no rounded corners, solid background; no duplicate screenshots; title not generic, misleading, infringing or already used | workbook sheet 2 |
| L-53 | M | English supported; title and description in English; the Geo-Block option set to "Yes" means rejection | workbook sheet 2 |
| L-54 | M | UX scenario and self-checklist match the app exactly. Every update is fully reviewed again. | L/distribute/app-approval-process |
| L-55 | M | Privacy policy, consent before collecting data, as little data as possible, third-party SDKs disclosed, no proxy or bandwidth-sharing SDKs | L/develop/guides/privacy-guideline |

## 4. Web engines by TV year

| Samsung | Chromium | LG | Chromium |
|---|---|---|---|
| Tizen 4.0 (2018) | 56 | webOS 4.x (2018–19) | 53 |
| 5.0 (2019) | 63 | 5.x (2020) | 68 |
| 5.5 (2020) | 69 | 6.x (2021) | 79 |
| 6.0 (2021) | 76 | 22 | 87 |
| 6.5 (2022) | 85 | 23 | 94 |
| 7.0 (2023) | 94 | 24 | 108 |
| 8.0 (2024) | 108 | 25 | 120 |
| 9.0 (2025) | 120 | 26 | 132 |
| 10.0 (2026) | 130 | | |

Sources: S/develop/specifications/web-engine-specifications.html and L/develop/specifications/web-api-and-web-engine

## 5. Official tools, and AI support

| | Tool | Use |
|---|---|---|
| Samsung | [tizen-agent-skills](https://github.com/Samsung/tizen-agent-skills) (official agent skills; the plugin is `tizen-sdk-skills`) | Build, install, debug, device logs, screenshots, Playwright on a TV or emulator. It covers tooling, **not** store or design rules. |
| Samsung | [Tizen TV MCP servers](https://developer.samsung.com/smarttv/develop/tools/additional-tools/vscode-mcp-server.html) | Project setup and TV Simulator control. Downloads are for Windows and Linux only. |
| LG | [webOS CLI](https://github.com/webos-tools/cli), webOS Studio, Simulator, Resource Monitor | Package, install, inspect, measure |
| LG | [Sample apps](https://github.com/webOS-TV-app-samples) | Back button, lifecycle, keyboard, player |

No official LG agent skills or MCP server found as of 2026-12-16. Community ones exist.
