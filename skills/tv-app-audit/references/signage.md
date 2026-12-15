# Signage apps: Samsung and LG commercial displays

Read on **2026-12-16**. `S` = https://developer.samsung.com/smarttv.

- **M** = required by Samsung's documentation. **P** = good practice for unattended screens, **not** a published rule. Never report a P item as a store requirement.
- IDs beginning `S-` or `L-` refer to [consumer.md](consumer.md).

## Know how the app is distributed first

| Route | Which rules apply |
|---|---|
| Samsung Seller Office, signage models | Samsung's signage test cases below, plus S-60 to S-64 |
| Samsung, installed directly or through a device-management system | No store QA. Use the test cases as a quality bar; certificates and privileges still decide whether it runs. |
| LG webOS Signage | LG's partner documentation (see the gap below), **not** the consumer LG checklist |
| A consumer TV used as a screen | Consumer rules if it goes through the consumer store; add the P items |

If the project doesn't show the route, ask the user; if you can't ask, report store rules as "if sold through the store". Don't apply the consumer LG rules (L-xx) to a webOS Signage app except as suggestions.

## LG documentation gap

The guides at https://webossignage.developer.lge.com need a **partner login** (they redirect to a sign-in page). The public home page lists the IDCAP API (one API for webOS Signage and commercial TVs), the SCAP API, JS Services, samples, SDK and firmware, but none of their rules. So:

- Mark LG signage rules "Not checked: needs LG partner documentation", and ask the user to sign in or supply the pages.
- Don't fill the gap from memory.

## Samsung: which test cases apply to signage

Samsung marks each test case TV / hospitality TV / Signage: [Common](https://developer.samsung.com/smarttv/develop/development-checklist/common.html), [Video](https://developer.samsung.com/smarttv/develop/development-checklist/video.html), [Account](https://developer.samsung.com/smarttv/develop/development-checklist/account.html).

| Area | Signage |
|---|---|
| General CO-GE-01 to 08, network CO-CN-01 to 03, uninstall CO-PR-01 | Yes |
| Install CO-IN-02, 03, 04 | Yes (CO-IN-01, Smart Hub Preview: no) |
| Keyboard CO-KI-01 to 10 | Yes |
| Sound CO-SO-02, 04 to 07 | Yes |
| Sound CO-SO-01, 03 | LFD displays only |
| Interface CO-UI-01, 06, 08, 11, 12 | Yes |
| Interface CO-UI-02, 04, 05, 07 | LFD displays only |
| Remote keys CO-US-01 to 05 (including Return) | LFD displays only |
| Video VI-GP, VI-PC, VI-SM, VI-SY | Yes (VI-GP-07, faster playback: LFD only) |
| Video sound VI-SO-01, 02 | LFD displays only |
| Multitasking CO-MT, prelaunch CO-PL, search CO-SE, slideshow CO-SL, CO-UI-03, 09, 10, 13, CO-US-06, 07 | **No** |
| Account AC-xx, device activation and pairing included | **No** (still test pairing, as a P item) |

## Samsung: required

| ID | | Rule | Source |
|---|---|---|---|
| G-01 | M in the store | Return on the home page shows the app's own HTML exit pop-up. The page lists Signage among its supported devices. Outside the store it isn't required, and a locked player may be better without it (G-29). | S/develop/guides/fundamentals/terminating-applications.html |
| G-02 | M in the store | S-04 and S-05 (network loss and errors) and S-06 (screensaver) list Signage too | see consumer.md |
| G-03 | M | Signage APIs (SystemControl, RemotePower, Timer, Syncplay, Document) exist from Tizen 6.5, need a **partner-level certificate** and a declared privilege: `systemcontrol` (also for RemotePower), `devicetimer`, `syncplay` | S/develop/api-references/samsung-product-api-references-signage.html?device=signage |
| G-04 | M | Moving from old SSSP (`b2bapis`): load `$WEBAPIS/webapis/webapis.js` and remove `b2bapis.js`, set `required_version` to 6.5, replace the SSSP privileges. Several calls have no replacement (URL Launcher address, standby, no-signal power-off, safety screen, Node server), so check the mapping table. | S/develop/migrating-applications/migrating-sssp-to-tizen.html?device=signage |
| G-05 | M | UDP or RTP playback uses AVPlayExtension, which needs its own script tag | same page as G-03 |
| G-06 | M | Target models and engines: check the signage groups and the web engine table | S/develop/specifications/signage-model-groups.html?device=signage, S/develop/specifications/web-engine-specifications.html?device=signage |

## Practice for unattended screens (P)

Nobody is there to press a button, so the main question is: **does the screen recover by itself?**

| ID | Check | Typical evidence |
|---|---|---|
| G-20 | **Starts by itself** after power loss or a reboot, and reaches content with no input | device test; autostart setting documented |
| G-21 | **Plays offline**: content and schedule are stored locally; a reboot with no network still shows the last content, never an error page | turn the network off, then reboot |
| G-22 | **Recovers from errors**: a bad file or stream is skipped; a stalled player is noticed and restarted; unhandled errors restart the app | inject a broken file; look for a watchdog |
| G-23 | **Errors stay off the public screen**: show fallback content and report the problem to the server | code; compare with S-04 if the app goes through the store |
| G-24 | **Runs for weeks**: no growth in memory, page elements, timers or listeners; video elements released. Code alone can show leaks but not prove there are none. On Tizen 10+, the Pms API reports memory use. | 24-hour run or longer with readings |
| G-25 | **Storage is bounded**: old content deleted, downloads checked and swapped in only when complete, few repeated small writes (they wear out flash memory) | code |
| G-26 | **Time is right**: time zone, daylight saving and clock changes handled; schedules don't depend on an uncorrected clock | tests with changed clocks |
| G-27 | **Screen care**: no fixed bright logo or text for long periods; content moves or rotates; on/off schedule used | content review |
| G-28 | **Playback is smooth**: no black gap between items; right in portrait and landscape; video-wall or group sync holds over hours | device test |
| G-29 | **Locked down**: the remote and buttons can't expose settings or leave the player, and staff have a documented way out | device test |
| G-30 | **Manageable from afar**: online status, app version, current content, screenshot or log, restart, and updates that can be rolled back | server and code |
| G-31 | **Pairing**: codes expire and can't be guessed; a replaced or revoked screen loses access; the device token isn't logged | code, tests |
| G-32 | **Readable from the real viewing distance**, which may be farther than a living room | on site |
