# Changelog

All notable changes to DisplayHelp. The format follows Keep a Changelog; versions follow Semantic Versioning.

## [Unreleased]

## [0.9.2] - 2026-12-30

- Right-click or Control-click the menu bar icon to quit DisplayHelp.

## [0.9.1] - 2026-12-21

- Screen Layout: hold Option and drop one screen onto another to mirror them.

## [0.9.0] - 2026-12-21

- Screen Layout: drag a screen to reposition it, or drag the menu bar strip to another screen to make it the main display. A screen stays at any offset you drop it, snapping to the positions Place… offers when close, with the same Keep/Revert confirmation.
- Screen Layout is taller and its menu bar strip larger. Place… greys out positions that would overlap a screen or leave one detached.

## [0.8.1] - 2026-10-23

- Documentation audit: README, user guide, FAQ, troubleshooting, rollout, data files, architecture and contributing notes brought in line with 0.8.0 (microphones, Output Volume picker, menu bar icon colors, Intel EDID Cap, Check for Update network note). Menu, layout, mirrored, Output Volume, Microphone, More Controls, data-actions and localized screenshots re-rendered from 0.8.0; new menu bar icon strip. The capture harness (`scripts/preview-redesign.py`) works with the current SwiftPM build layout and links the shared updater module.

## [0.8.0] - 2026-10-23

- **Output Volume** names the current output in a picker: choose another to switch the Mac's default output now, like Sound › Output. It remembers nothing.
- Added a **Microphone** picker below Output Volume: the Mac's default input right now, switchable like Sound › Input, with no external display needed. Full-setup profiles save the active microphone and select it on load; a profile's microphone wins over the per-display Mic rows.
- Added **Mic** under More Controls on external displays, below Audio: pick the room's microphone once and it becomes the Mac's default input whenever that display connects, or when the mic arrives after the display. Remembered per display, carried in full-setup profiles, cleared by Forget This Display and Reset All. A missing mic leaves the input alone and says so in Recent Events. Importing profiles offers to map each saved mic to one of this Mac's input devices, and a saved mic whose identity changed is matched by name when exactly one input carries it.

## [0.7.3] - 2026-10-23

- With a Signal Cap set and the EDID Cap off, the card says "Optional: turn on Enforce at EDID level if the display still reports a higher input.", so the toggle is not mistaken for missing while the cap's Keep/Revert countdown greys it out. README and user guide explain why the cap and the EDID step are two separate Keep/Revert changes.

## [0.7.2] - 2026-10-23

- The menu bar icon is drawn as green outlines once more than one screen is connected: two displays side by side when extended, two stacked rectangles when mirrored. With one screen it stays the plain glyph. Its shape still shows the arrangement.
- The icon turns orange when something waits on you: a Keep/Revert countdown, a profile restore, profiles that could not load, or a Signal Cap that is set but not yet in effect (not applied, written but waiting for a reconnect, or another EDID override in the way).
- The icon turns red when the last display change or revert failed, or when a Signal Cap leaves a display with no usable mode. Orange and red show even with one screen.

## [0.7.0] - 2026-10-12

- Every display card shows the requested signal when the mode is HiDPI (`Desktop 1920×1080 · Signal 3840×2160 @ 60 Hz (HiDPI)`), and Copy Diagnostics has a `Signal (requested):` line.
- On external displays the plain size is listed before the HiDPI entry of the same size in the Resolution picker.
- Added Signal Cap (More Controls, external displays, Intel and Apple Silicon): Off, 4K at 30 Hz, 1440p, 1080p or 720p. Each level is a size ceiling plus a pixel-rate ceiling (4K at 30 Hz, or the level's size at 60 Hz). It hides larger sizes and constrains Best for Display, Match Laptop, Detect Displays and the refresh picker.
- With a Signal Cap set, a caption under the Resolution picker says "Sizes above <level> are hidden by Signal Cap.", and Copy Diagnostics has a `Signal Cap:` line.
- The Signal Cap lowers the mode on connect and whenever something else raises it, and substitutes a saved profile mode above the cap without editing the profile.
- Setting, changing or clearing the Signal Cap runs under Keep/Revert; Revert restores the previous cap and mode.
- Added the EDID Cap (Apple Silicon): "Enforce at EDID level (advanced)" gives macOS a trimmed copy of the display's own EDID so timings above the cap no longer exist, under Keep/Revert. falls back to the Signal Cap if a macOS update removes the private interface. Changing or clearing the Signal Cap turns it off.
- After the EDID Cap is turned on or off, DisplayHelp puts back the remembered arrangement and the remembered modes of every display; macOS otherwise treats the renegotiated display as new, mirrors it and makes it the main display.
- While the EDID Cap is active the card says "macOS now treats this display as 1920×1080 @ 60 Hz at most.", and Copy Diagnostics reports `EDID Cap: active (EDID in use <8 hex>)` and `Virtual EDID probe: supported/unsupported`.
- The EDID Cap is re-applied on connect and wake while the display's EDID matches (its own or the trimmed copy), and paused when it does not.
- The EDID Cap is built from the same EDID on every scan: DisplayHelp takes the fullest registry copy, and the display's live EDID when the registry copy is truncated.
- A trimmed EDID left behind by a crash during the EDID Cap trial is cleared the next time DisplayHelp sees the display.
- Profiles, and the Previous and Default setups, carry each external display's Signal Cap level and the EDID Cap toggle, shown in the preview; older profiles leave both alone, and the first automatic load of an imported profile never turns the EDID Cap on.
- The EDID Cap now works on Intel Macs: it writes a model-wide macOS display override through DisplayHelp Updater (needs the self-service updates approval), takes effect after reconnect or restart, has no auto-revert, and is removed by Uninstall and Reset All DisplayHelp Data.
- The EDID Cap works on displays whose only detailed timing is their native size (a Wacom DTK246 lists 1080p only as a CTA video code and a standard timing): the trimmed EDID gets a first detailed timing built from the largest kept progressive video code or standard timing (the CTA-861 timing for a video code; for a standard timing the CTA one, else the VESA DMT timing the code names, else the timing the formula the display declares gives: CVT reduced blanking, CVT standard blanking or GTF per its range descriptor, so the display is never handed a preferred timing it did not claim). Interlaced codes never qualify. Before, the cap was refused with `noTimingUnderCap`.
- The trimmed EDID's range limit never drops below the cap level's class pixel clock or the pixel clock of any kept video code or standard timing (1080p at 100 Hz under the 1440p cap needs 297 MHz; 1920×1200 at 85 Hz needs 281 MHz), so no kept timing is outside it.
- A CTA-861-H Video Format Data Block (which can name sizes above the cap) is dropped from the trimmed EDID like the other timing lists, and the validator refuses an output that still carries one.
- The hash of the trimmed EDID is saved before it is applied, apart from a kept cap's own hash, so a crash during the Keep/Revert trial on Apple Silicon is recognized at the next launch even when macOS reports the trimmed copy as the display's EDID, and the display's own EDID is given back; Keep, Revert and the clear itself retire the marker, so a trim identical to the display's EDID is never cleared twice, and a kept cap is re-applied after a dead trial for another level.
- Forget This Display asks for confirmation in a dialog that comes to the front; the previous in-window sheet did not reliably appear after the display's "…" menu closed, so the click looked like nothing happened. Copy Diagnostics has a `Busy` line saying whether, and why, Forget and Reset All are disabled.
- Forget This Display and Reset All DisplayHelp Data say "DisplayHelp is still finishing a display change. Try again in a moment." when a click lands while a display operation is in flight, instead of doing nothing.
- Forget and Reset All DisplayHelp Data give an Apple Silicon display its own EDID back before the record goes; if that reset fails, nothing is forgotten and the message says so. Revert keeps the trial marker until the reset has taken.
- Turning the EDID Cap on while macOS already reports the trimmed copy (a profile applied after a relaunch) keeps the display's own EDID on record instead of the trim, so the next wake does not pause the cap as a changed display.
- A standard timing outside DMT on an EDID 1.4 display with no range descriptor resolves to CVT standard blanking, as the spec prescribes; the DMT 2048×1152 row uses its published 2250-pixel reduced blanking.
- After an automatic EDID Cap re-apply, the arrangement restore waits its turn on the hardware queue and stands down during a trial, a profile load or a reset.
- Copy Diagnostics on Intel prints the override file as `EDID (in use, …)` beside the display's own EDID, and never labels another unit's saved bytes as this display's own.
- After the EDID Cap is re-applied automatically on connect or wake, the remembered arrangement and modes are put back, as they are after a manual apply.
- On Intel, a Signal Cap change removes the EDID override inside the same Keep/Revert trial; if the updater refuses the removal, the trial rolls back instead of saving a cap level that no longer matches the override.
- When the EDID Cap is refused, the message says why in plain words ("this display offers no size within the cap on this connection", an extension format DisplayHelp cannot trim, or an EDID it could not read in full), in all 11 languages; Recent Events keep the raw reason.
- Copy Diagnostics lists each display's EDID as hex (`EDID (256 bytes): 00ff…`), so a refused cap can be reproduced from the paste.
- Under the hex, Copy Diagnostics decodes the EDID: manufacturer, product, serial, date, blocks and checksums, every detailed, standard and established timing, the range limits, the CTA video codes and the HDMI block.
- When the EDID Cap is refused, the `EDID Cap:` line of Copy Diagnostics carries the raw reason (`EDID Cap: off (trim: noTimingUnderCap)`), so it sits next to the EDID it refers to and not only in Recent Events.
- When the EDID Cap is turned on, the display's own EDID is saved with it; once the override is in place (when macOS reports the trimmed copy as the display's EDID), Copy Diagnostics prints both, each decoded, plus a `Trim:` line: whether the first detailed timing was synthesized and from what (CTA-861, DMT or CVT reduced blanking), how many timings and video codes were removed, the range-limit change and any dropped blocks.
- The decoded range limits honor the EDID 1.4 offset flags (a 360 Hz panel no longer reads as 105 Hz), and interlaced detailed and established timings say so.
- A scan that reads no EDID from the registry, which happens for a moment after a reconnect, no longer pauses the EDID Cap with "display changed"; the cap stays as it was until the EDID is readable again.
- Standard timings with aspect code 00 decode as 16:10 from EDID 1.3 onward (they were read as square until 1.4), so a 1280×800 or 1920×1200 standard timing is kept under a cap that allows it instead of being dropped.
- With a Signal Cap set, a size whose fastest refresh is above the cap stays in the Resolution picker at its fastest refresh under the cap (1080p at 60 Hz when 120 Hz is over the cap) instead of disappearing.
- Intel EDID Cap: the override file's path is saved to disk before DisplayHelp Updater is asked to write it, even during a trial or profile restore, and a removal is sent to the updater even when the file is not there yet. A reply lost to the timeout, a crash before Keep, or a settings file that cannot be saved can no longer leave an override that Forget, Reset All or Uninstall would not find. The cap is not re-applied while a Reset All or Forget Display is running.
- The installer quits every running copy of DisplayHelp before installing, not only the one in /Applications.
- Diagnostics list each display's EDID serial string, so support can tell whether identical monitors are distinguishable by hardware.
- FAQ explains how to compare serial strings on identical monitors.

## [0.6.13] - 2026-10-06

- After an update, the relaunched app shows a short "DisplayHelp was updated to …" notice, so the quit-and-reopen is explained.
- The installer waits 10 seconds instead of 20 for running copies to quit before stopping them itself.
- The "You're up to date" dialog offers Set Up Self-Service Updates… when the helper is not yet approved, so the one-time approval can happen before any update exists.
- Install reloads the approved DisplayHelp Updater before using it, so it still works after a Homebrew upgrade or a reinstall unloaded the helper.

## [0.6.12] - 2026-10-06

- Install starts as soon as it is clicked; the "Installing" notice no longer waits for OK before sending the request.

## [0.6.11] - 2026-10-06

- Updates now complete on shared Macs with fast user switching: the installer stops DisplayHelp copies running in other users' sessions instead of giving up, and restarts the app in every signed-in session afterwards. The app treats that stop as a normal Quit, so a pending display trial is still reverted.
- Added an MDM configuration profile (mdm) that pre-approves the login agent and DisplayHelp Updater by Team ID, so managed Macs get Install without an administrator.

## [0.6.10] - 2026-10-06

- Check for Update… can install the update itself: after an administrator approves "DisplayHelp Updater" once in Login Items & Extensions, standard users click Install and a signed privileged helper downloads the release package, verifies its Developer ID signature and notarization, and runs the installer.
- The Check for Update and self-service update dialogs are translated into all ten additional languages.

## [0.6.9] - 2026-10-06

- Added Check for Update… beside Quit. It reads the latest GitHub release, compares versions numerically and offers to open the installer package download; nothing is installed from inside the app.
- DisplayHelp can be installed with Homebrew from the `hov172/displayhelp` tap: `brew install --cask displayhelp`.

## [0.6.8] - 2026-09-27

- Start at login now applies to every account on the Mac: the installer ships a global LaunchAgent instead of registering a per-user login item on first launch. The in-app Start at Login toggle is gone; turn it off per account in System Settings › General › Login Items › Allow in the Background. Upgrades remove the old per-user login item, and the uninstaller removes the agent.
- The menu opens at the height of its content on macOS 27. Earlier builds could open with an empty band above the Profile row.

## [0.6.7] - 2026-09-25

- Each external display's status line ends with the HDCP state macOS reports. DisplayHelp only reads HDCP state; it never changes or negotiates protection.
- Added **Check HDCP** under More Controls to read the state again, with repeater and topology details when the DisplayPort receiver reports them. Copy Diagnostics includes the HDCP result and raw register values.
- Added a one-click hint for a smoother refresh rate when an external display runs below 50 Hz and a faster mode exists at the same size.
- Fixed brightness, contrast and monitor volume on macOS 26, where the display service moved in the system registry.

## [0.6.6] - 2026-09-23

- Kept the active profile label and language control stable during periodic read-only hardware checks; pending settings changes still invalidate the label and block language restarts.
- Added Restore Previous Setup after a successful profile switch and an explicitly saved Default Setup. Both persist across restarts and restore through preview and Keep/Revert; a failed undo-snapshot save rolls back the profile switch. Defaults are never inferred from an earlier first connection.
- Added macOS UUID disambiguation for profiles and reversible changes on displays with identical hardware identities. Missing or duplicate UUIDs remain blocked; UUID-based profiles require manual preview and do not auto-load.
- Prevented identical monitors from reading or overwriting shared reconnect preferences. Separate nicknames and DDC controls remain unavailable for ambiguous hardware identities.
- Replaced nested favorite assignment menus with two Favorite rows inside a collapsible Quick Switch Profiles section: choose a profile directly, then use the separate Preview button. The section explains that these shortcuts remain available across profile changes. Empty slots offer profile creation. Expansion is remembered; Save Current Setup as Default is inside, while both restore buttons remain visible outside.
- Added system-wide Favorite 1/2 shortcuts using native hotkey registration. Assigned favorites open the existing preview; removing a favorite releases its shortcut. Conflicts are reported below the affected slot, with local shortcuts retained as a fallback.
- Added display UUIDs to Copy Diagnostics and localized the new profile and shortcut messages in all eleven supported languages. Native-speaker review remains pending.

## [0.6.5] - 2026-09-21

- Added native macOS localization for all 374 app-owned strings in eleven languages: English, German, Spanish, French, Italian, Japanese, Korean, Brazilian Portuguese, Simplified Chinese, Traditional Chinese and Arabic.
- Added a globe menu using the native per-app language preference, with Follow System and a restart confirmation. Follow System uses macOS language preferences and the bundled translations; macOS does not generate translations. Language is independent of saved display profiles.
- Adapted controls and recovery buttons to longer translations; added Arabic right-to-left presentation while preserving physical display geometry and technical values.
- Fixed confirmation dialogs appearing behind the app; native alerts and the Keep/Revert panel retain foreground visibility and keyboard focus.
- Checked the newest four languages against Apple terminology and corrected 36 entries. Independent native-speaker review remains pending.
- Fixed an import-mapping crash by attaching display and audio menus before activating their layout constraints.
- Updated user/helpdesk documentation, screenshots, downloadable guides and release assets. Existing profile data remains compatible.

## [0.6.4] - 2026-09-21

Full release. Compact menu, visible placement/rotation, and detailed troubleshooting traces. Existing audio behavior is retained.

- Each display card now shows its detected side/alignment and rotation beside an always-visible Place menu. Placement actions name both screens; nonstandard layouts show Custom position. Make Main is available in Place.

- Diagnostics now include up to 20 recent events with linked change IDs, before/requested/readback layout details, verified rotation results, and explicit Keep/Revert/timeout/disconnect/quit/failure outcomes. Full history remains local.

- Fixed placement of the main display: normalize the full desktop around the existing primary display, preserving its role and requested edge/center alignment. Placement events now include the chosen alignment.

- Compact screen layout and audio controls; advanced per-display controls expand under More Controls.
- Detect Displays, fixes, connection history and diagnostics are grouped under Troubleshooting.
- Menu height follows its content within the available display height; longer configurations scroll.
- Added an isolated native preview and refreshed documentation screenshots and downloadable guides. Profile storage remains compatible.

## [0.6.3] - 2026-09-20

Full release. Feedback and suggestions are welcome.

### Added
- Output Volume follows the active macOS audio device, including built-in speakers, with supported volume and mute controls and live audio-device/property updates. Unsupported fixed-volume outputs explain the limitation.
- Monitor Volume now explicitly labels the separate external-monitor DDC control. Diagnostics distinguish system output volume/mute from monitor volume. Output volume and mute do not change saved display/profile preferences.

## [0.6.2] - 2026-09-20

Testing release. Feedback and suggestions are welcome.

### Added
- Identify Displays shows temporary numbers and names matching Screen Layout on each connected desktop. Mirrored screens share a group; labels disappear after five seconds or a display-configuration change without intercepting clicks or changing settings.

### Documentation
- Refreshed all current UI captures for 0.6.2, including Identify Displays, and clarified main-display selection and profile saving. Updated downloadable guides and testing-release assets.

## [0.6.1] - 2026-09-20

### Added
- **Forget This Display…** removes one external display's remembered name and reconnect preferences, preserving saved profiles and connection history. The confirmation warns when enabled automatic profiles include the display.
- **Turn Off All Automatic Profiles**, alongside existing optional per-profile automatic-loading toggles. Saved and imported profiles default to manual loading.
- **Reset All DisplayHelp Data…** offers a separate, confirmed fresh start with a recoverable backup. It clears active preferences/profiles/history while preserving current hardware settings, custom fixes and Start at Login.

### Changed
- Completed data-management instructions and replaced every earlier-version screenshot with 0.6.1 captures; refreshed downloadable guides and the complete screenshot archive.
- Renamed the history action to **Clear Connection History** and clarified that it preserves profiles and display preferences.

### Fixed
- Installer now asks the running app to quit normally before replacing it, waits for rollback/exit, and refuses the upgrade if the app remains active. It launches the new version after installation instead of reopening the old process.
- Installer scripts leave other boot volumes alone and skip launching at the login/setup screen.
- Menu now requests an explicit height of up to 900 points, limited by available screen space, instead of accepting macOS's short default popover. Additional controls remain scrollable.
- Added six installer lifecycle regression checks covering upgrades, refused quits, fresh installs, other volumes and console sessions.

## [0.6.0] - 2026-09-20

### Added
- Full and layout-only profiles, two favorite slots, and app-local Command–Option–1/2 shortcuts.
- Compact numbered screen diagram with combined mirrored labels, main display and rotation indicators; relative placement with edge or center alignment.
- One floating 20-second Keep/Revert confirmation for manual display changes, verified readback, timed rollback and rollback on normal Quit.
- Copy Diagnostics, explanations for unavailable controls, and explicit recovery from damaged profile files with a last-good backup.

### Fixed
- Save known settings only after verified success and confirmation; failed changes cannot become remembered preferences.
- Preserve exact mirror leaders and partial mirror groups when restoring profiles.
- Require unique EDID/DDC identity matches and readable DDC limits before sending writes.
- Restore layout without changing unrelated picture levels; use fresh level reads after full display reconfiguration.
- Keep the selected profile name unchanged until its restore is confirmed.

### Changed
- Polished spacing, layout labels and progress messages; removed duplicate confirmation actions.
- Packaging preserves installers from previous releases.
- Updated guides, screenshots and release assets. Hardware testing covered the connected Samsung and built-in display; availability on other connections remains hardware dependent. Existing profiles remain compatible.

## [0.5.2] - 2026-09-18

### Fixed
- Reset Display Preferences preserves ColorSync profile files while clearing WindowServer display settings.
- Added a regression check that intercepts deletion and restart commands without resetting a real display session.

### Documentation
- Reduced screenshot file sizes without changing pixels, added compact clickable README previews, and refined the public guide’s typography, tables and page layout.
- Added installable custom-fix examples: a harmless setup demo and an optional Dock restart, with local installation and usage instructions.
- Replaced menu and restore-preview images with live 0.5.1 captures with a Samsung external display connected; added an indexed gallery of display controls, profiles, import mapping and confirmations.
- Updated screenshot captions, user guide, FAQ, troubleshooting, rollout and capture instructions for the observed mirrored setup and 30 Hz status.
- Corrected identity portability, duplicate-display limitations, EDID and refresh-rate fallbacks, profile loading and data-file guidance.
- Updated the public how-to guide with screenshots beside the relevant steps, including Custom Fixes installation, confirmation and the successful demo result.
- Brought the README into line with the public guide, including all 24 UI screenshots, installation instructions and both example scripts.

## [0.5.1] - 2026-09-18

### Changed
- Simplified display copying, level readback updates, audio refresh and refresh-rate formatting without changing user-facing behavior.
- Reused the app's history store and removed unused icon-script variables.

## [0.5.0] - 2026-09-18

### Added
- Manual profile restore preview with current → saved values and missing-display, unavailable-mode and audio warnings.
  The native dialog fits short messages and scrolls longer lists without becoming oversized.
- Opt-in automatic profile loading at launch or when the exact display set connects, with debounce and conflict rejection.
- JSON export/import for one or all profiles, explicit display/audio mapping between Macs, validated values and conflict-safe names.
- MDM deployment instructions for per-user profile files. Imports preserve existing profiles and disable automatic loading until opted in.

### Documentation
- Refreshed README menu and compact restore-preview screenshots, profile workflow guides and MDM deployment notes.
- Minimum requirement remains macOS 14 Sonoma; universal builds support Apple Silicon and Intel.

## [0.4.0] - 2026-09-18

### Added
- Profiles capture display positions, main display and the active system audio output, alongside per-display audio preferences.
- Profile restore progress and hardware readback report partial restores, missing displays and unreadable settings.

### Fixed
- Profiles restore arrangements before exact saved modes, including refresh rates omitted from the size picker and
  the built-in panel when it leads a mirror set. Restoring saved modes no longer runs mirror recommendations.
- Saving waits for pending hardware writes and reads actual settings; rotation completes before mode and layout restoration.
- Current-profile status compares all saved fields against actual readings and refreshes while the menu is open.
- Old profile files remain compatible; ambiguous display identities are skipped rather than restored to the wrong panel.
- DDC percentage conversion rounds consistently to avoid losing a brightness step on save/restore.
- Reconnect restoration uses the refreshed arrangement and clears enforcement state for disconnected displays.

## [0.3.4] - 2026-09-18

### Fixed
- A pixel-exact (non-HiDPI) saved mode is no longer enforced on the Retina built-in panel at launch or connect; it
  is the tiny-UI state Detect Displays exists to rescue. HiDPI presets still apply.

## [0.3.3] - 2026-09-18

### Fixed
- A mirror set found split at launch or reconnect (laptop on 2560×1600 under a 1920×1080 TV, typically after Laptop
  Leads Mirror was switched off while the app was not running) is repaired by re-mirroring, since a follower cannot be
  set directly (CGError 1001). The same fallback now covers the follow-along after a TV mode change.

## [0.3.2] - 2026-09-18

### Added
- **Overwrite with Current Settings** submenu in the Profile menu, listing every profile. The Update shortcut still
  appears for the profile last applied or saved this session.

## [0.3.1] - 2026-09-18

### Fixed
- Save Current Setup As… showed no name field: the field sat in the header row where it had no width. It now
  appears on its own row with focus, Save and Cancel.
- After an uninstall that kept data, a reinstall did not turn Start at Login back on. The uninstaller now clears the
  first-launch flag.

## [0.3.0] - 2026-09-18

### Added
- **Audio** picker per display: which output device becomes the system default whenever the display connects. Lists
  every output the Mac has (the display's own HDMI audio, a 3.5 mm run, a USB dock, an AirPlay receiver, a
  presentation gateway's driver). Remembered and included in profiles. Public CoreAudio only.

## [0.2.1] - 2026-09-18

### Fixed
- The installer could "relocate" the app onto another copy found by Spotlight instead of installing to
  /Applications, leaving the receipt written and the app missing. The bundle is now marked non-relocatable in the
  package's component plist. 0.2.0's pkg is superseded.

## [0.2.0] - 2026-09-18

Validated on a MacBook Pro (16:10 Retina panel) mirrored to a Samsung 4K TV over HDMI. Every default below that
mentions a display came from that session.

### Versioning
- `VERSION` file is the single source of the marketing version; `CFBundleVersion` is the git commit count, so two
  builds of the same version are distinguishable. About and the footer show "0.2.0 (build)".

### Displays
- Menu bar app that identifies displays from their EDID and remembers each one by vendor, model and serial.
- One-time Mirror / Extend prompt per display; the choice is re-applied at every reconnect.
- Preferred mode, brightness, contrast, volume, rotation and underscan remembered per display and re-applied at
  launch and at connect; once per connection if macOS drifts the mode.
- The external display leads the mirror set by default so both share one logical size; **Laptop Leads Mirror**
  toggle per display for a full-screen laptop instead.
- A mirror set is kept on one size in both directions: change either side and the other follows, or the laptop
  snaps to the external's size when the external cannot render the laptop's.
- Detect Displays: rescan, fix a wrong mirror lead, rescue a pixel-exact laptop mode, apply recommendations.
- Match Laptop and Best for Display recommendations, restricted to EDID-guaranteed sizes, preferring the HiDPI
  mode at native pixels over pixel-exact 4K.
- Resolution picker lists only EDID-guaranteed sizes plus the current one; refresh rate picker per size.
- Rotation, underscan, Make Main and Place for extended displays.
- Dock restarted after display changes that end mirrored, debounced across a burst of changes.

### Profiles
- Named whole-setup profiles: save, apply, update, remove. The menu shows the profile currently in effect.

### Fixes
- Reset Display Preferences (admin): clears WindowServer's display database and restarts it.
- Custom fix scripts from the user's scripts folder, with ownership and permission checks, rescanned on menu open.
- Uninstall from the app: login item, bundle, receipt, optional data purge. Same script usable from MDM.

### Interface
- Grouped card per display with an aligned label column, plain status line, state dot and display-type symbol.
- Menu bar icon reflects mirrored / extended / alone.
- Title-style labels, SF Symbol lock for admin actions, accessibility labels on every icon-only control.
- About panel and footer with Ayala Solutions branding; version from the bundle.

### Packaging
- `scripts/package.sh` builds a universal, signed `.app` and `.pkg`; login item registered on first bundled launch.

### Fixed during validation (since 0.1.0)
- Best for Display chose pixel-exact 3840×2160 on a 4K TV and saved it as the preset.
- 1680×1050, advertised by the TV but unrenderable, could be picked and produced snow.
- A late EDID name left a "Display N" placeholder saved as the display's name.
- The Laptop Leads Mirror checkbox did not redraw after a profile changed it.
- Ghost known-display entries created when the EDID arrived after the display.
- Mirror requests on an already-mirrored set failed with CGError 1007.
- DDC writes retried forever on ports that refuse them (Apple Silicon HDMI).

## [0.1.0] - 2026-09-17

Milestone build: menu bar monitor with EDID identity and history, one-click Mirror/Extend remembered per display,
resolution picker, built-in and DDC brightness, bundled and custom fix scripts, app bundle and pkg installer with
login item, rotation, underscan, Make Main and Place, DDC contrast and volume, preset enforcement, native size and
recommendations from EDID, Detect Displays, Dock restart after mirror changes.
