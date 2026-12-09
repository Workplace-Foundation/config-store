---
name: update-windows-os-versions
description: Monthly check of Windows 10/11 minimum OS versions in compliance/compliance_os_versions.json (the Windows10 and Windows11 sections, plus the Windows-Notification-Template-Text.CU-month text), against Microsoft's regular Patch Tuesday releases and the Windows Insider blog. Use when the user says things like "check windows updates", "update windows os versions", or asks to walk through/guide through the Windows OS version update.
---

# Update Windows OS versions (monthly check)

This is a recurring, interactive process. The user approves every change one
channel at a time — this skill is a checklist, not a script to run
unattended. Never bulk-apply changes without walking through them as
described below. Covers Windows only - see the separate
`update-apple-os-versions` skill for macOS/iOS/iPadOS.

## 0. The gate: wait for the CURRENT month's Patch Tuesday, then apply LAST month's level

**Check this FIRST, before anything else — before repo hygiene, before
creating a branch.**

**Standing rule, confirmed by the user.** Two separate things, don't
conflate them:

- **The gate (when to run this check at all)**: the current month's own
  Patch Tuesday (second Tuesday) must have already passed. Compute that
  date first, before anything else. If today is before it, **stop here -
  do not fetch builds, do not propose anything, do not create a branch**.
  Say plainly that the gate hasn't opened yet and name the date it will.
  (This was gotten wrong once: on 2026-12-03, the check started on the
  assumption "it's December, so apply November's level" without checking
  that December's own Patch Tuesday - 2026-12-08 - had passed yet. It
  hadn't, so the check should not have started that day at all.)
- **The level to apply (once the gate is open)**: month N-1's regular
  (second-Tuesday) Patch Tuesday level - e.g. once December's Patch
  Tuesday has passed, apply *November's* level, not December's own (which
  only just released and hasn't had a cycle to prove stable). Don't ask
  which level to use - this part is settled.

(The only thing to ask about is the *year* boundary - confirm if genuinely
ambiguous, e.g. January applying December of the *previous* year.)

Compute the *target* month's (month N-1's) exact Patch Tuesday date too,
separately from the gate date, before searching for builds, so you don't
accidentally pick up an out-of-band or a later month's release.

## 1. Repo hygiene (once the gate is open)

```
git status --short                    # must be clean before switching
git checkout main
git fetch origin --prune
git merge --ff-only origin/main
git branch -v                         # any local branch fully merged into main ([gone]) -> git branch -d it
git checkout -b YYYY-MM-DD-update-windows-os-versions
```

Use today's actual date for the branch name. Only delete local branches that
`git merge-base --is-ancestor <branch> main` confirms are merged — never
force. Keep this as its own branch/PR, separate from any Apple update done
the same day.

## 2. Read current state

Read `compliance/compliance_os_versions.json`'s `Windows10` and `Windows11`
sections, and `Windows-Notification-Template-Text.CU-month`.

## 3. Source of information

- Regular Patch Tuesday builds: search for `"<Month Day, Year>" KB Windows
  1<0|1> <channel> build` style queries, and cross-check against Microsoft's
  own `support.microsoft.com/.../servicing/os/...` KB articles when a
  result links one - they're authoritative over third-party trackers, which
  sometimes swap 22H2/23H2 build numbers (22621.x is the 22H2 base,
  22631.x is 23H2 - watch for this specific mix-up).
- Beta/Experimental Insider channel flights: fetch
  `https://blogs.windows.com/windows-insider/` for the most recent post
  list, then fetch the most recent "Announcing new builds for ..." post
  directly and ask it which channel(s) and build number(s) it covers - the
  channel isn't always obvious from the title alone.

## 4. Walk through each channel, one at a time

For every tracked key (Windows10: 22H2; Windows11: 22H2, 23H2, 24H2, 25H2,
any Beta/Experimental entries, 26H2, 26H1, Future):

1. Find that channel's regular build for the target month (see step 0).
2. If unchanged: state "no change" and move on (still show it, don't skip
   silently).
3. If changed: present old → new with the KB number and release date, cite
   sources, then **wait for explicit approval** before editing the file.
4. Watch for these gotchas:
   - **Frozen/EoS channels**: `Windows11.22H2` is frozen (End of Servicing)
     - never propose a bump for it without the user raising it first.
   - **A channel reaching its own EoS mid-cycle** - two different shapes,
     check Microsoft's own release-information page
     (`learn.microsoft.com/en-us/windows/release-health/windows11-release-information`)
     for the exact per-edition columns rather than assuming either:
     - **Partial** (e.g. 24H2 Home/Pro EoS on 2026-10-13, Enterprise/
       Education continuing to 2027-10-12): flag it and ask whether to
       freeze the key (like 22H2) or keep bumping it (e.g. because the
       fleet is Enterprise/Education) - don't assume either way.
     - **Full** (both editions columns say "End of updates"): **before
       concluding this and freezing the key, verify it twice.** An
       automated fetch of this exact page has twice reported a channel
       (23H2) as fully, permanently frozen while *missing a real table
       row* showing it still received a regular monthly build the next
       month - caught only because the user screenshotted the live page.
       "This channel will never update again" is a high-stakes, hard-to-
       un-ring claim (it stops enforcing any future minimum at all), so:
       re-fetch and re-read the specific version's own release-history
       table (not just the summary table) before trusting an "End of
       updates" reading, and if anything about the fetch felt incomplete
       or the page has collapsible/expandable table UI, say so and ask the
       user to confirm visually rather than asserting the freeze. Only
       once confirmed: freeze the key at its actual final build (check the
       "Latest build" column - it may be a later out-of-band release, not
       the last regular Patch Tuesday one) and say so plainly, same
       treatment as 22H2.
   - **Hotpatch-affected channels (24H2/25H2/26H2)**: see step 5, don't skip
     the baseline-month check.
   - **Insider channel builds - prefer real device telemetry over the
     newest announced flight.** The Windows Insider blog announcing a
     build doesn't mean every enrolled device has it yet - there's no
     per-device rollout feed to check this against (unlike Apple's GDMF
     `SupportedDevices`), but if the user has real fleet data (an Intune
     compliance report, a device list, etc.) showing devices still on an
     older flight, use *that* build as the proposal instead of the newest
     announced one - bumping past what real devices have actually reached
     would mark currently-compliant devices non-compliant. If the user
     has no device data for a given channel (e.g. nothing currently
     enrolled), ask whether to still hold back a cycle rather than jumping
     straight to the newest flight, rather than assuming either way.
   - **Insider channel branch changes**: an Insider channel (Beta,
     Experimental) can have its underlying build-number branch retired and
     moved to a new one mid-cycle (this happened in November 2026: Beta
     channel moved from branch 26220 to branch 26320 via an enablement
     package). When this happens:
     - Explain the mechanism plainly before proposing anything: an
       enablement package is the same lightweight flip used for annual
       feature updates, delivered through ordinary Windows Update: any
       device still on the old branch upgrades to the new one on its own,
       it is not stuck (caveat: Windows Insider flights can still be
       staged/gradual, so a small delay for some devices isn't impossible -
       there's no per-device rollout visibility like Apple's GDMF
       `SupportedDevices` to check this against).
     - Ask the user whether to retire the old key or keep it frozen as a
       safety net (don't default to either). If kept frozen, name the
       retirement reason and the branch-move date in its comment, and add a
       `TODO: remove once confirmed empty` note.
     - Name the new key to match the existing convention (full branch
       number, e.g. `26H2-Beta26320`, not a shortened form) and place it in
       the same relative position the old key held, unless told otherwise.
5. Apply each approved change immediately with Edit before moving to the
   next channel — don't batch silently.

## 5. Hotpatch baseline-month check (24H2, 25H2, 26H2 only)

These three channels can run Windows Hotpatch, which has its own quarterly
cadence: one "baseline" month per quarter (restart required, same build for
hotpatch-enrolled and non-enrolled devices) followed by two "hotpatch" months
(no restart, hotpatch-enrolled devices get a *lower* build number than the
regular monthly release for the same content).

Before proposing a build for 24H2/25H2/26H2, check Microsoft's official
Hotpatch release notes page (e.g.
`support.microsoft.com/en-us/servicing/os/hotpatch/windows-11/2025/release-notes-for-hotpatch-on-windows-11-enterprise-version-25h2`)
for the target month:

- **Baseline month**: use the regular build - hotpatch and non-hotpatch
  devices converge on it, no divergence to handle.
- **Hotpatch (non-baseline) month**: **use the lower hotpatch-track build**,
  not the higher regular/restart build. The higher regular build is a
  stricter minimum than hotpatch-enrolled devices can reach that month,
  which would mark fully-patched hotpatch devices non-compliant. (Established
  rule, confirmed by the user.)

Always state in the file's `_comment` which kind of month it was and which
build was chosen, so the next review doesn't have to re-derive it.

## 6. Summarize, then commit/push/PR

- Show a full before/after table (all tracked channels, not just the
  changed ones) before committing.
- Commit message: list every change with old → new and the KB/source; call
  out explicitly any EoS decision, branch-retirement, or hotpatch
  baseline/non-baseline determination made this cycle, and flag anything
  relevant for *next* cycle (e.g. "next month is a hotpatch month, use the
  lower build then").
- `git push -u origin <branch>`, then `gh pr create` with a body mirroring
  the commit message. Assignee defaults to `@me` unless told otherwise.
  Reviewers only if asked.
- If there's genuinely nothing to change this cycle, say so — no empty
  commits. Delete the branch if it ends up empty.
