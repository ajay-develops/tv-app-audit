---
name: tv-app-audit
description: Use when auditing, reviewing or preparing a Samsung Tizen or LG webOS app, whether a consumer smart TV app (IPTV, streaming, Seller Office, Seller Lounge) or a digital signage player (commercial displays, SSSP, webOS Signage), before building or submitting a package, after a store or QA rejection, or when changing Back/exit, focus, playback, network, screensaver, autostart, packaging or store documents.
---

# TV app audit

Check a TV app against Samsung's and LG's published rules, prove each finding, then fix what was agreed.

## 1. Choose the rules

| The app | Read |
|---|---|
| Consumer TV app: people use it with a remote; sold through the TV's app store | [references/consumer.md](references/consumer.md) |
| Signage player: unattended content on commercial displays, usually paired and managed from a server | [references/signage.md](references/signage.md), plus the consumer rules it points to |
| Both, or a signage app sold in the consumer store | both files; report them separately |

Decide from the README, `config.xml`, `appinfo.json` and the code. State your choice and why in the report. Ask only if it is really unclear.

Then read the project's own notes, if present: `docs/TV_AUDIT.md`, `CLAUDE.md`, store checklists, handoff or status notes, and earlier reports in `docs/audits/`. They hold commands, the store status and accepted exceptions.

The rule files are a snapshot. If they are more than 30 days old or a submission is next, reopen the pages marked ★ and tell the user what changed. If you can't go online, give the snapshot date in the report.

## 2. Keep the platforms apart

Samsung and LG rules conflict, and so do consumer and signage rules. For every finding and fix, state the effect on the other platforms the code serves. Put differences behind the platform layer, not in shared interface code, and test each one. Example: Samsung requires an app-drawn exit pop-up, while LG wants Back to show Home. Adding the pop-up in shared code fixes one store and breaks the other.

## 3. Check

1. Note the commit, version, uncommitted changes, and what each store or fleet runs now. Judge the **current source**; if a package in review differs, say so in the row.
2. Go through every ID in scope: rejection reasons first, then mandatory, then recommended or practice. Where one ID points to several rules, give each its own row. If the user limits the IDs, list the rest as not checked.
3. Use the strongest evidence available:

   | Evidence | How |
   |---|---|
   | Code and package | Source, and the **built** `config.xml` / `appinfo.json`, not just templates |
   | Automated | The project's typecheck, tests, and a syntax check against the oldest supported engine |
   | Running app | At 1920×1080: every screen with keys only, then pointer only. Measure sizes and contrast. |
   | Emulator or device | `tizen-sdk-skills` if installed (Samsung); webOS CLI (LG) |

4. Compare the store documents, listing and screenshots with the app. A mismatch is a finding.

## 4. Report

Write `docs/audits/YYYY-MM-DD.md`, or put the report in your reply if the user wants read-only. Start with the app type, platforms and counts (mandatory and other failures separate), then one row per ID, failures first:

| ID | Platform | Result | Evidence | User sees | Fix, and effect on other platforms |
|---|---|---|---|---|---|

- **Pass**: `file:line`, a test name or a measurement.
- **Code OK, needs a device**: the code is right, but only a TV or display proves the result.
- **Fail (M)**, **Fail (R)** or **Fail (P)**: evidence, and how to reproduce it. If a rule depends on a distribution route nobody has confirmed, write "Fail (M) if sold through the store". Report demo or placeholder code as such.
- **Needs a device**: exact steps and expected result, grouped so the user can do them in one sitting. This covers the real exit screen, native playback, screensaver, power loss, launch time, remote keys, system keyboard and long runs.
- **N/A**: the reason. LG rejects wrong N/A answers.
- **Not checked**: the reason, such as documentation behind a partner login.

End with what was not checked and what the user has to do. Then show the user the findings and wait for their choice, unless they already said to fix.

## 5. Fix

Mandatory first: failing test, fix, full test run. Update the store documents, then re-check each ID.

## Don't

- Overwrite a package that is in review: find out where the build writes, and copy the submitted file elsewhere first.
- Change anything in a store portal or on live displays, commit, or push unless the user asks.
- Present a recommendation or practice item as a store requirement, or fill a documentation gap from memory.
- Call the app compliant or ready while mandatory items still need a device.
