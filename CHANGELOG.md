# Changelog

## 1.2.1 (unreleased)

- Restore sender edits, manual filter runs and Inbox actions on Thunderbird 162 after its native message-window API was removed.

## 1.2.0 (unreleased)

- Support Thunderbird 161. Verified with 172 native checks on Thunderbird 161.0 for macOS in a disposable offline profile, including a restart.
- Extend the Thunderbird compatibility ceiling to 160 after 172 native checks pass on 160.0/macOS in an isolated offline profile, including a restart.
- Extend the Thunderbird compatibility ceiling to 159 after 172 native checks pass on 159.0/macOS in an isolated offline profile, including a restart.
- Extend the Thunderbird compatibility ceiling to 158 after 172 native checks pass on 158.0/macOS in an isolated offline profile, including a restart.
- Add **Run Filters** beside Get Messages in the main folder-pane toolbar. Run each independent IMAP/POP account's enabled manual filters once on its own Inbox, with local rule order, whole-run preflight, progress and stopping between accounts.
- Add **Mark All Read** beside Run Filters for every independent IMAP/POP Inbox, including accounts without filters. Preserve other folders and filter rules, and let Thunderbird synchronize read flags normally.
- Share one operation queue between both Inbox actions, disable competing actions across mail tabs/windows, and show compact accessible icons in narrow sidebars.
- Synchronize complete supported filters across explicitly selected IMAP/POP accounts, including actions, enabled state, execution triggers and per-account folder destinations.
- Add the shared-filter manager with source/link previews, detached native editing, conflict review, explicit duplicate/missing-copy recovery and marker-only unlinking.
- Create a new shared filter directly from the manager with Thunderbird’s native rule editor, including in accounts with no filters. Keep creation as a draft until the account preview is saved.
- Show existing source filters in an inline scrollable list so the picker cannot open upward over other fields. Exclude already-shared copies, and disable selection when no available unlinked filters exist.
- Add a light/dark filter icon to Thunderbird's Spaces Toolbar that opens the shared-filter manager in a tab and returns to it on later clicks.
- Preview each account’s filter order with the new or linked copy highlighted, update insertion placement as it changes, and show the position field only when creating a copy.
- Align **Edit conditions and actions…** with the reference-account dropdown, with matching control heights and wrapping on narrow screens.
- Mark shared copies in Thunderbird’s native Message Filters window and distinguish unrecognized shared links.
- Make manual runs process included shared filters in each linked account's Inbox by default, with a prechecked scope checkbox and an unchecked single-folder option. Preserve local order and destinations, preflight every copy before processing messages, and report progress, cancellation and partial failures without automatic retry.
- Clarify manual filtering with **Run automatically**, a counted **Run selected filters** button and filter/folder previews. Add a separate **Run all enabled filters** action covering the current account's full list, including search-hidden rules, with the same shared-account scope option and preserved selection/search/flags.
- Add shared sender destinations for mixed-account selections while preserving ordinary filter behavior and rejecting managed-copy bypasses.
- Persist desired changes before native writes, checkpoint each account, verify saved files through private copies and recover interrupted operations without duplicating successful saves.
- Extend strict schemas, localization, package checks and failure/restart tests. Core native integration covers ESR 140/153 and releases 156/157/158; the latest native-list/manual-run/Inbox controls are validated on Thunderbird 156.0, 157.0.1 and 158.0/macOS, with 172 native checks, 131 Node checks and 8 runner checks passing. Production-XPI lifecycle, connected IMAP and broader platform qualification remain open.
- Isolate macOS test applications as well as profiles: remove updaters only from the disposable copy, disable updates there and refuse sandboxed startup. This prevents a pending update in the installed application from being invoked by later tests.

## 1.1.0

- Add **New Tag…** beside each **Tag Message** dropdown in Thunderbird's filter editor.
- Reuse Thunderbird's name/color dialog and select the created tag while preserving other actions and unsaved filter edits.
- Support already-open editors, multiple windows, and added/changed action rows; remove controls when the add-on is disabled.
- Verify real tag/filter dialogs, cancellation, duplicate names, selection preservation, and saved tag actions in an offline disposable profile.

## 1.0.0

- Add senders to compatible existing message filters from the message-list context menu.
- Support exact native From comparisons and an optional domain-text mode.
- Reject unsupported filter logic and mixed-account or oversized selections.
- Save additions in one batch with live-state rollback on failure.
- Include generation-checked menus, localized feedback, built-in editor routes, packaging, and automated checks.
