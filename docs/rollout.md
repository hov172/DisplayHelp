# DisplayHelp rollout checklist

For IT admins deploying to a fleet. Users do not need this: the README covers install for one Mac.

Release notes for 0.9.2 (163) are in [release-0.9.2.md](release-0.9.2.md); for 0.9.1 (162) in [release-0.9.1.md](release-0.9.1.md); for 0.9.0 (160) in [release-0.9.0.md](release-0.9.0.md); for 0.8.0 (154) in [release-0.8.0.md](release-0.8.0.md); for 0.6.8 (124) in [release-0.6.8.md](release-0.6.8.md) and for 0.6.7 (122) in [release-0.6.7.md](release-0.6.7.md); release validation for 0.6.6 (120) is recorded in [release-0.6.6.md](release-0.6.6.md). Prior live built-in speaker volume/mute validation remains in [release-0.6.3.md](release-0.6.3.md). This does not complete the checklist below: room hardware checks, MDM deployment,
ticket baselines and the two-week/semester observations must be recorded by the deploying team.

## 0. Requirements
- macOS 14 Sonoma or later. Apple Silicon or Intel; the package is universal.
- An MDM that can push a `.pkg` (Jamf, Kandji, Mosyle, Intune, Addigy all work). Ad-hoc signed builds are fine on managed Macs.
- For unmanaged or BYOD Macs: a Developer ID and notarization, see step 4.

## 1. Baseline (before any install)
- [ ] Export ticket counts tagged projector/display for the last two semesters. Record totals per month in this file.
- [ ] Note the median time-to-close for those tickets.
- [ ] Confirm the fleet is on macOS 14 or later and which MDM will push the pkg.

## 2. Build
```bash
./scripts/package.sh                                    # ad-hoc signed, fine for MDM-managed Macs
SIGN_IDENTITY="Developer ID Application: School (TEAMID)" \
INSTALLER_IDENTITY="Developer ID Installer: School (TEAMID)" ./scripts/package.sh
```
Outputs `build/DisplayHelp.app` and `build/DisplayHelp-<version>.pkg`.

## 3. Pilot (3–5 rooms, two weeks)
- [ ] Install the pkg on pilot Macs with the MDM. The postinstall starts the app for the logged-in user; the global LaunchAgent starts it at login for every account.
- [ ] In each room: plug into the projector, answer Mirror in the prompt, unplug, replug, confirm it mirrors on its own.
- [ ] Rename the projector in the menu to the room name, then **Profile › Save Current Setup As…** with the same name.
- [ ] When upgrading from a version before 0.4.0, re-save pilot profiles to capture positions, main display and system audio. Change the setup, recall the profile, and confirm verification succeeds.
- [ ] In 0.5.0 or later, review a profile preview and cancel it; confirm the display settings stay unchanged.
- [ ] Opt one profile into automatic loading, reconnect its exact display set, and confirm it restores once.
- [ ] Export and import a profile; check device mapping, preservation of existing profiles and automatic loading disabled on the import.
- [ ] Test a missing display or unavailable audio output and confirm the restore reports a partial result.
- [ ] On a 4K TV press **Best for Display** and check the selected mode. Expect 1920×1080 HiDPI when a suitable native HiDPI mode is offered; record the actual refresh rate and connection. Use the [current screenshot guide](README.md#screenshots) to locate controls; its sample values are not a hardware target.
- [ ] In Extend mode verify **Place… → Make [display name] Main** and relative placement, then drag a screen and the menu bar strip in Screen Layout and confirm Revert restores the arrangement, and Option-drag one screen onto another to mirror, then Extend; return to the intended room arrangement before saving its profile.
- [ ] In a room with a long cable or an older projector, pick a plain size, set **Signal Cap** (More Controls) to the projector's level, keep it, and confirm on the projector's input-info menu. Unplug and replug; the cap should hold. On Apple Silicon, try **Enforce at EDID level (advanced)**: confirm the arrangement comes back after the flicker, then sleep and wake and check the card still reads "EDID Cap: active". Save the room profile afterwards so it carries the cap.
- [ ] On an Intel pilot Mac: approve self-service updates (**Check for Update… › Set Up Self-Service Updates…**), set a Signal Cap, turn on **Enforce at EDID level (advanced)** and confirm the card reads "EDID Cap: written, takes effect after reconnect or restart". Reconnect the display or restart; the card should read "EDID Cap: active" and System Settings should list nothing above the cap.
- [ ] Try the brightness slider on the projector. No slider means no usable DDC reading was available; monitor settings, adapter and connection support can affect it. Nothing else changes.
- [ ] Helpdesk-only: create `~/Library/Application Support/DisplayHelp/scripts/` and drop a test `.sh` (owned by the user, mode 0755) to confirm "Custom fixes" appears.
- [ ] After two weeks collect `~/Library/Application Support/DisplayHelp/history.jsonl` from each pilot Mac and count `connected` vs `applyFailed`.
- [ ] On one pilot Mac run **Troubleshooting → More → Uninstall DisplayHelp…** and confirm the app, `/Library/LaunchAgents/com.displayhelp.app.plist` and receipt are gone, then reinstall.

- [ ] Save one full profile and one layout-only profile, assign favorites 1 and 2, and confirm the latter leaves picture levels and audio unchanged.
- [ ] Change a resolution, allow the 20-second countdown to expire, and check the previous setup returns; repeat and choose Keep Changes.
- [ ] Test relative placement with edge and center alignment, and verify the numbered layout against the physical screens.
- [ ] Copy Diagnostics and review identifiers before sharing with helpdesk.

- [ ] On a test account, clear connection history and confirm saved profiles and monitor preferences remain.
- [ ] Forget a test monitor and reconnect with automatic profiles disabled; confirm it asks again and the saved profile library remains available.
- [ ] Confirm Turn Off All Automatic Profiles preserves favorites and manual profile loading.
- [ ] On a test account with backed-up data, run Reset All DisplayHelp Data and verify the backup exists, custom fixes/login setting remain, and current hardware settings do not change.
- [ ] Upgrade while DisplayHelp is running; verify the new version appears after the installer closes and relaunches the app.

## 4. Fleet
- [ ] Use the signed and notarized pkg from the GitHub release (0.2.1 onwards). Unmanaged and BYOD Macs open it without Gatekeeper prompts.
- [ ] Push the pkg fleet-wide. Optional: push approved custom scripts to each user's scripts folder via MDM (must be owned by that user).
- [ ] Compare ticket counts to the baseline after one semester. Target: -50%.

## Where things live on a Mac
| Item | Path |
|---|---|
| App | `/Applications/DisplayHelp.app` |
| Connection history | `~/Library/Application Support/DisplayHelp/history.jsonl` |
| Known displays and presets | `~/Library/Application Support/DisplayHelp/known-displays.json` |
| Profiles | `~/Library/Application Support/DisplayHelp/profiles.json` |
| Custom fix scripts | `~/Library/Application Support/DisplayHelp/scripts/*.sh` |
| Logs | `log show --predicate 'subsystem == "DisplayHelp"' --last 1h` |

## Removing it
From the app: **Troubleshooting → More → Uninstall DisplayHelp…**. From MDM, as root:

    /bin/zsh /Applications/DisplayHelp.app/Contents/Resources/DisplayHelp_DisplayHelp.bundle/Contents/Resources/uninstall.sh \
        /Applications/DisplayHelp.app purge /Users/<name>

`keep` instead of `purge` leaves the user's profiles and history in place. The script refuses any path that is not `DisplayHelp.app`.

## Pre-approving the login agent and updater with MDM

macOS 13 and later let an MDM approve background items before anyone signs in. The profile in
[`mdm/DisplayHelp-BackgroundItems.mobileconfig`](../mdm/DisplayHelp-BackgroundItems.mobileconfig) is a
`com.apple.servicemanagement` payload with one rule, `TeamIdentifier` = `N859JA9UCJ`, which covers both the login agent
and the **DisplayHelp Updater** helper. Import it into your MDM unchanged, or copy the rule into an existing Service
Management payload, and scope it to the DisplayHelp Macs at device level.

With the profile in place, **Check for Update… › Set Up Self-Service Updates…** completes without the administrator
approval step, and **Install** appears for standard accounts straight away. Users cannot turn these items off in Login
Items & Extensions while the profile is installed. The profile approves only items signed by Ayala Solutions; it does not
grant any other privilege, and the updater still installs nothing but signed, notarized DisplayHelp releases.

## Deploying profiles with MDM

The exported JSON array is also the on-disk format. Seed it at
`~/Library/Application Support/DisplayHelp/profiles.json` for each target user while DisplayHelp is closed, then
launch the app as that user. Use the actual home directory from your MDM inventory, not a literal `~` in a root
script. The file must be readable and writable by that user; use mode `0600` and a user-owned directory.

1. Configure a pilot Mac, save its setups, and export them using **Profile › Export… › All Profiles…**.
2. On a destination Mac, use **Import Profiles…** to map display, audio output and microphone identities, then export the adapted file.
   Identity keys include vendor, model and serial; built-in panels and audio devices often differ between Macs.
   Do not copy one laptop's identities fleet-wide and expect them to match another laptop.
3. For each destination user, back up an existing `profiles.json`. Deployment replaces that file; use the app's
   Import command instead when existing user profiles should be merged and retained.
4. Stage the JSON beside the destination and rename it atomically after setting ownership and permissions. Restart
   DisplayHelp to read it. A malformed file is rejected and logged; keep the backup for rollback.
5. To enable a managed automatic choice, set `"autoApply": true` on exactly one profile for each display set.
   Omitted/false means manual only. The interactive Import command always resets this flag to false, so enable it
   on the destination before exporting an automatic deployment template.
   Profiles carry each display's `signalCapLevel` and `edidCap`. A seeded file has no `imported` flag, so its first
   automatic load can turn the EDID Cap on where it is supported; set `edidCap` to `false` or remove it if you do not
   want that.
6. Test with all expected displays connected, then with one absent. Only an exact, unambiguous match should load
   automatically. Review the restore result; unavailable modes and missing audio devices remain hardware limits.

Exports contain display, audio output and microphone identifiers. Distribute them through the same controlled MDM channels as other
per-user settings. Files are limited to 2 MB, 200 profiles and 16 displays per profile. Deployment is a seeded
configuration, not an enforced managed preference: users can subsequently edit their profiles.

- [ ] Confirm Identify Displays numbering matches each room’s extended and mirrored layouts, including three or more screens where available.

- [ ] Verify Output Volume follows built-in speakers, USB audio and HDMI switches; unsupported outputs should show an explanation. Check external changes made with volume keys and Control Center. Confirm profile restoration does not alter live system volume/mute. Choose another device in the Output Volume picker and confirm the Mac's default output switches.
- [ ] Choose another input in the **Microphone** picker and confirm the Mac's default input switches (Sound › Input agrees).
- [ ] In a room with a conference bar or dock mic: pick it in the display's **More Controls › Mic**, unplug and replug the display, and confirm the Mac's default input follows. Set Zoom/Teams to "Same as System" on the room Mac and confirm the call uses the bar.
- [ ] Export a full profile with a Mic preference and import it on another Mac; confirm the import dialog offers "Mic: ‹name›" mapping and the mapped mic is selected on the first manual load.

## Language pilot checks

- [ ] Verify Follow System and an explicit globe selection on a separate test account; restart and confirm the chosen language.
- [ ] Test longer translations, Arabic direction, keyboard navigation and VoiceOver in representative rooms.
- [ ] Have native speakers review the warnings and terminology before broad multilingual deployment. Automated coverage and online terminology checks do not establish native fluency.
