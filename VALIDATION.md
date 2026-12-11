# Validation

## Thunderbird 162 compatibility — December 11, 2026

The manifest-only 1.2.1 build loaded in Thunderbird 162.0, but the native suite stopped when creating a message window for its sender-filter fixture. The same removed component was used by the add-on's sender filtering and Inbox actions. Thunderbird also changed the native filter service to accept a user-initiated flag in place of the message window. The updated 1.2.1 build uses Thunderbird 162's API for sender edits, manual filter runs and marking Inboxes read, with the legacy call signatures retained for earlier Thunderbird versions.

All **172 native checks** passed on Thunderbird 162.0 for macOS, including the seed run and a separate restart of the same disposable offline profile. Production syntax and JSON checks, **131 Node checks**, **8 Python runner checks**, and the production XPI inventory and source-hash check also passed. Native results are in `test-results/shared-native162-check.json`. Connected IMAP processing and Windows/Linux remain unverified for this build.

In a second disposable offline profile, Thunderbird's Add-on Manager installed the rebuilt 1.2.1 XPI over the previous 1.2.1 build. The installed XPI matched the rebuilt file byte for byte and remained active after restart. The check called Thunderbird's local-file installation API directly. Results are in `test-results/production-xpi162-check.json`.

## Thunderbird 161 compatibility — November 28, 2026

The manifest allows Thunderbird `161.*`. All **172 native checks** passed on Thunderbird 161.0 for macOS, including the seed run and a separate restart of the same disposable offline profile. Both processes exited successfully. The suite exercised sender edits, native tag dialogs, shared-rule persistence and recovery, the Message Filters controls, the Spaces Toolbar shortcut, and both all-Inboxes actions. Results are in `test-results/shared-native161-check.json` and its accompanying log.

Production syntax and JSON checks, **131 Node checks**, and **8 Python runner checks** passed. The Node suite verified the production XPI's file inventory and source hashes. The rebuilt package version is **1.2.0**.

In a second disposable offline profile, Thunderbird's Add-on Manager reported the earlier `160.*` package as incompatible, installed the rebuilt production XPI over it at the same version, and reported the replacement active after restart. Results are in `test-results/production-xpi161-check.json`. This check called the local-file installation API directly. The interactive installation prompt, connected IMAP, and Windows/Linux remain unverified for this release.

## Thunderbird 160 compatibility — November 15, 2026

The manifest's maximum version is now `160.*`. On the installed Thunderbird 160.0 for macOS, the full native suite passed **172 checks** across a seed process and a separate restart of the same disposable offline profile. Both processes exited successfully without a timeout, using an updater-free temporary application copy. Coverage includes production Experiment loading, sender edits, native tag dialogs, shared-rule persistence and recovery, native Message Filters controls, the Spaces Toolbar shortcut and both all-Inboxes actions using synthetic accounts and messages. Evidence: `test-results/shared-native160-check.json` and `.log`.

Production syntax and JSON checks, **131 Node checks**, **8 Python runner checks**, and the actual-XPI inventory/source-hash check pass. The rebuilt package remains version **1.2.0**, with maximum version `160.*`. The installed application and normal Thunderbird profile were not changed. Connected IMAP processing, Windows/Linux behavior, and production-XPI installation/lifecycle remain unverified.

## Thunderbird 159 compatibility — October 29, 2026

The manifest's maximum version is now `159.*`. On the installed Thunderbird 159.0 for macOS, the full native suite passed **172 checks** across a seed process and a separate restart of the same disposable offline profile. Both processes exited successfully without a timeout, using an updater-free temporary application copy. Coverage includes production Experiment loading, sender edits, native tag dialogs, shared-rule persistence and recovery, native Message Filters controls, the Spaces Toolbar shortcut and both all-Inboxes actions using synthetic accounts and messages. Evidence: `test-results/shared-native159-check.json` and `.log`.

Production syntax and JSON checks, **131 Node checks**, **8 Python runner checks**, and the actual-XPI inventory/source-hash check pass. The rebuilt package remains version **1.2.0**, with maximum version `159.*`. The installed application and normal Thunderbird profile were not changed. Connected IMAP processing, Windows/Linux behavior, and production-XPI installation/lifecycle remain unverified.

## Thunderbird 158 compatibility — October 19, 2026

The manifest's maximum version is now `158.*`. On the installed Thunderbird 158.0 for macOS, the full native suite passed **172 checks** across a seed process and a separate restart of the same disposable offline profile. Both processes exited successfully without a timeout, using an updater-free temporary application copy. The add-on loaded its production Experiment schema and namespace. Coverage includes sender edits, native tag dialogs, shared-rule persistence and recovery, native Message Filters controls, the Spaces Toolbar shortcut and both all-Inboxes actions using synthetic accounts and messages. Evidence: `test-results/shared-native158-check.json` and `.log`.

Production syntax and JSON checks, **131 Node checks**, **8 Python runner checks**, and the actual-XPI inventory/source-hash check pass. The rebuilt package remains version **1.2.0**, with maximum version `158.*`. The installed application and normal Thunderbird profile were not changed. Connected IMAP processing, Windows/Linux behavior, and production-XPI installation/lifecycle remain unverified.

## Thunderbird 157 compatibility — October 4, 2026

The manifest's maximum version is now `157.*`. On the installed Thunderbird 157.0.1 for macOS, the full native suite passed **172 checks** across a seed process and a separate restart of the same disposable offline profile. Both processes exited successfully without a timeout; the add-on loaded its production Experiment schema and namespace. The suite exercised sender edits, native tag dialogs, shared-rule persistence and recovery, native Message Filters controls, and both all-Inboxes actions using synthetic accounts and messages. Evidence: `test-results/shared-native157-check.json` and `.log`.

Production syntax and JSON checks, **131 Node checks**, **8 Python runner checks**, and the actual-XPI inventory/source-hash check pass. The package is still version **1.2.0**. The installed package in a normal profile was not replaced; connected IMAP processing, Windows/Linux behavior, and production-XPI installation/lifecycle remain unverified.

## New shared-filter creation and source picker — September 20, 2026

The shared-filter manager now opens Thunderbird’s native editor to create a new draft, including when the source account has no filters. Accepting the dialog returns to the account/destination form; only the manager’s preview and Save write account filters. Existing source filters use a six-row inline listbox with scrolling, keeping the list in the page flow instead of opening a popup over preceding fields.

- **131 Node checks** and **8 Python runner checks** pass. New coverage includes creation from an empty account, creating copies without adopting existing filters, cancellation preserving source selection, excluding already-shared filters, preserving the original source index after exclusion, the all-shared empty state, account eligibility and open-editor checks, and blocked shared state refusing creation.
- **172 native checks** pass on **Thunderbird 156.0 on macOS**, including seed and restart processes. The production `createRuleDraft` API/schema opens an empty detached native list; cancel, window close and acceptance leave the inspected account filters unchanged. An accepted rule previews new copies across IMAP/POP accounts. Evidence: `test-results/new-shared-filter156-check.json` and `.log`.
- Production syntax/JSON, whitespace and actual-XPI inventory/source-hash checks pass. The rebuilt package remains version **1.2.0**.
- The browser connector’s automatic approval review blocked the local visual preview because it flagged possible exposure of copied repository files. The new picker’s visual layout and keyboard interaction have not been verified in a browser. Earlier browser checks below cover earlier layouts.

These checks use synthetic offline fixtures and a disposable application/profile. The normal Thunderbird profile was not modified or updated, and the new creation flow has not been exercised on ESR 140/153 or Windows/Linux.

The source-picker follow-up excludes already-shared copies instead of displaying disabled rows that can show a focus outline without changing the selection. The focused manager suite, syntax/JSON checks and actual-XPI package check were rerun; the native suite was not repeated for this UI-only refinement.

## Mark All Read toolbar action — September 18, 2026

The current 1.2.0 package adds **Mark All Read** beside **Run Filters**. It marks each independent IMAP/POP account's Inbox read using Thunderbird's native folder operation, including accounts with no filters. Both actions share the operation queue and disable each other across mail tabs/windows.

- **127 Node checks** and **8 Python runner checks** pass, together with production syntax/JSON, whitespace and actual-XPI inventory/source-hash checks. New cases cover filter-independent account scope, missing/virtual/deferred/changed Inbox preflight, native failures with partial results, captured action routing, cross-window exclusion and read-specific cancellation/error messages.
- **165 native checks** pass on **Thunderbird 156.0 on macOS**, including successful seed/restart exits without timeouts. Evidence: `test-results/inbox-actions156-check.json` and `.log`.
- The production toolbar was exercised with three synthetic POP accounts. All three Inboxes became read, including an account with no filters. Other folders' unread flags, message flags, selected folder, saved rule bytes and message counts were preserved. Repeated clicks and a competing filter click did not run additional actions. Existing filter-action coverage still passes.
- Placement is Get Messages, Run Filters, Mark All Read, New Message. Both labels fit a 520-pixel folder pane; both compact buttons fit at 260 pixels without overflow. The actual screenshot `test-results/inbox-actions156-check-inboxes.png` was visually inspected.

Tests use offline synthetic messages in a marked disposable profile and an updater-free temporary application copy. No real mail was processed or normal-profile add-on installed. Live IMAP synchronization, ESR 140/153, Windows and Linux were not exercised for this addition; Thunderbird manages server synchronization of read flags.

## All-Inboxes toolbar button — September 18, 2026

The 1.2.0 package adds **Run Filters** to the folder-pane toolbar, between Get Messages and New Message. It runs each independent IMAP/POP account’s own enabled manual filters on its Inbox, with no shared-group expansion or dependency on the selected folder.

- **122 Node checks** pass, including account ordering, whole-run preflight, duplicate Inbox rejection, partial failure, stopping between accounts, stale accounts/requests, manual-only eligibility, shared-copy execution without expansion, queue ownership, cross-window click exclusion, listener/control cleanup and coexistence with Message Filters controls. The actual-XPI inventory/source-hash check is included.
- **8 Python runner checks** pass. Production JavaScript syntax/JSON and whitespace checks pass.
- **160 native checks** pass on **Thunderbird 156.0 on macOS**, including successful seed/restart exits with no timeout. Evidence: `test-results/inbox-run156-check.json` and `.log`.
- Thirteen new native assertions exercise the production button and background bridge: placement beside Get Messages, visible label at 420 pixels, compact button without overflow at 260 pixels, existing/new mail tabs, immediate locking across tabs, queued cancellation without actions, all three synthetic POP Inboxes, each account’s own rules, exactly one copy per account despite repeated clicks/shared markers, exclusion of disabled and incoming-only rules, Stop Execution ordering, unchanged selected non-Inbox messages and unchanged saved rule bytes.
- The actual Thunderbird toolbar screenshot is `test-results/inbox-run156-check-inboxes.png`. The native harness uses only offline synthetic messages in a marked disposable profile and an updater-free temporary application copy. New-profile onboarding is closed for the toolbar screenshot.

The first fixture run exposed that `addMessage` itself executes incoming rules. The harness now seeds messages before installing its incoming-only exclusion rule, so manual filtering is measured independently of delivery. This change retains the incoming-only exclusion assertion.

The new feature has not been run against the user’s real mail, a connected IMAP server, ESR 140/153, Windows or Linux. The existing manifest range is unchanged. No installation into the normal profile or publication was performed during validation.

## Shared filters — 1.2.0 candidate, September 16, 2026

The full model, native adapter, coordinator, manager and shared sender menu are implemented and included in `dist/sender-to-filter-1.2.0.xpi`. Baseline was `45502831acd1e96d2d35343c0e88e28cdfafde68` / 1.1.0. The historical checkpoints below describe earlier states, not the current runtime.

- `npm run check`: production syntax and JSON checks pass.
- `npm test`: **110 Node tests pass**, including the 33 pre-existing checks. Tests cover strict portable definitions, ownership, folder slots, exact snapshots, intent limits, crash/checkpoint recovery, storage failure before writes, partial/native I/O failure, uncertainty, stale previews/revisions, the shared/ordinary queue, drift/relink/unlink, duplicate cleanup, final account revalidation, mixed-account menus, partial-success notification counts and trusted runtime-message routing.
- Six manager/coordinator tests execute the production page logic and coordinator: create/preview/back/cancel do not write, explicit save does; native-edit cancellation preserves state; unlink preserves the rule; incomplete mappings block preview; corrupted state remains visible and preserved. Filter-order checks cover first/middle/last insertion previews and empty accounts, and confirm the chosen order matches the saved lists; linking preserves the selected position and hides the insertion control; reopening reads the saved lists. Invalid positions are not previewed, and unselected accounts cannot block form validation. HTML-like rule names are rendered as text.
- Eight native-list unit tests verify ownership-based labels (including same-name independent filters and malformed links), selection scope, recycled rows, preservation of native cells/data, already-open/loading windows, cleanup and reinitialization. They also exercise checked/unchecked interception, single-use requests, queued/active cancellation, restoring controls and clearing progress while preserving unrelated native runs. The latest cases cover separate selected/enabled counts and previews, folder changes, enabled filters hidden by search, missing folders, local enabled-run completion/failure/cancellation, native localization restoration and cleanup when another add-on wraps the same native update function.
- Four manual-run controller tests cover all linked Inboxes, ordinary/shared mixed selections with local order and no duplicate execution, complete preflight before any actions, account identity and rule changes, missing/duplicate/unknown copies, failure, cancellation and stopping later jobs without retry. A background bridge test verifies fresh durable state is read while holding the coordinator queue, and invalid state cannot start a run.
- The package test builds and opens the **actual XPI** with Python zipfile. It verifies the exact runtime inventory, byte-for-byte source hashes, manifest entry points and matching version. No fixtures, test-only Experiment, scripts, docs, plans or dependencies are in the production archive.
- `python3 tests/native_runner_test.py`: **8 runner checks pass** without launching Thunderbird.
- Native suite: **100 checks pass on each ESR version and 147 on release 156** on macOS. Each result covers the seed process and a separate restart of the same disposable profile, with successful exits and no timeout. ESR runs precede the later native-list, manual-run and sidebar features; their runtime checks were run on 156.

| Binary | Final evidence | Result |
|---|---|---|
| Thunderbird 140.0 ESR | `test-results/shared-esr140-check.json` and `.log` | 100 passed, headless |
| Thunderbird 153.0 ESR | `test-results/shared-esr153-check.json` and `.log` | 100 passed, headless |
| Thunderbird 156.0 release | `test-results/filter-run-ux156-check.json` and `.log` | 147 passed, visible-window mode |

The ESR applications came from Mozilla’s official release archive, were mounted read-only, and had their original application signatures verified. The runner launched only updater-free, locally signed temporary copies, using offline profiles containing synthetic accounts and no real credentials. Version numbers above are reported by the actual runtime. Intermediate headless 156 evidence is in `test-results/shared-implementation-check.json`.

Native coverage includes the existing sender/tag behavior, all 50 initial shared prerequisites, production API/schema loading, independent IMAP/POP eligibility, rejection of hard-linked rules files, complete Unicode rule export, all 13 supported actions prepared for each of six execution bits on both account types, production detached-editor cancel/close/accept without saving the source, create and saved readback, ordinary-API ownership bypass rejection, sender append and duplicate no-op, explicitly selected duplicate-marker cleanup, unlink preserving the independent rule, and persisted production state after a real restart. Full action persistence/order was tested separately by the prerequisite fixtures; preparing an action for a trigger is not proof of mail delivery through that trigger.

The manager was also inspected in a local browser using synthetic fixtures: desktop light/dark appearance, a 390-pixel viewport without horizontal overflow, source selection, edit/preview/save and explicit account-qualified destinations. Those browser checks use a fake browser API and establish UI behavior/layout, not Thunderbird integration. Visible Thunderbird native dialogs were driven by the test harness; no manual user-profile testing is claimed.

The later filter-order UI refinement was checked in the local browser in desktop light and 390-pixel dark layouts. New copies appear among existing filters, disabled filters are labelled, long names wrap, and placement changes keep the highlighted row visible inside the scrollable list. Linking an existing filter hides the position field and highlights its retained position. Syntax, Node and actual-XPI package checks were rerun and the 1.2.0 XPI rebuilt.

The subsequent **Edit conditions and actions…** alignment fix scopes the layout to its reference-account row. Browser inspection of the production HTML/CSS with synthetic accounts measured both controls at 42 pixels high with identical vertical centers at a 1280-pixel viewport. In a 390-pixel dark preview, the button wraps below the dropdown without horizontal overflow. The focused manager tests and actual-XPI inventory/content check were rerun, and the 1.2.0 XPI rebuilt; no new native filtering run was needed for this HTML/CSS-only change.

Native Message Filters indicators were then verified in the isolated 156.0 application. Twelve additional checks cover two account windows, ordinary/shared/mixed selections, search with reused rows, checkbox behavior, reordering, badge placement without shifting the enabled column, and unchanged native rule data/file bytes before and after closing the manager. The actual chrome screenshot `test-results/shared-indicators156-check-shared-list.png` was inspected: the Shared badge and folder-only Run Now note are visible. The earlier 100-check visible 156 result remains in `test-results/shared-visible156-check.json`. No actual mail was processed by the indicator checks; Run Now’s single-folder behavior was confirmed in the installed application’s `FilterListDialog.js` source, which passes only the selected rows and one chosen folder to `applyFiltersToFolders`.

The subsequent user-requested manual-run feature changes that default for selected shared filters. The 123-check result includes the production native button, parent/background event bridge, durable group lookup, native filtering service and completion callback. Synthetic messages in two linked POP Inboxes are marked read and moved to their own mapped destinations even when the selected filter is disabled; other folders and an unlinked account remain untouched. Unchecking the new option exercises the original native handler on one chosen folder. A changed linked copy blocks all message actions, Stop cancels a queued request, and shared state remains current after execution. The inspected actual chrome screenshot is `test-results/shared-run156-check-shared-run.png`. This proves offline POP manual execution of those actions on 156, not network delivery, every action/trigger, IMAP message processing or ESR runtime behavior for the new controls.

The sidebar refinement uses Thunderbird's supported `spaces` API and bundled light/dark SVG icons without adding permissions. Eight further native assertions verify one labelled icon, opening/selecting the manager in a new tab, returning to it without duplicates, and reopening it after closure, both before and after process restart. The actual screenshot `test-results/shared-space156-check-shared-space.png` was inspected and shows the filter icon and manager page in Thunderbird. The earlier 123-check manual-run result remains available separately. An initial sidebar-harness attempt compared the loaded extension URL with the package's archive URI; correcting that test-only expectation produced the passing 131-check result.

The manual-filtering UX refinement adds **Run automatically**, counted **Run selected filters** and **Run all enabled filters** buttons, and separate filter/folder previews. Sixteen further native assertions verify labels and layout, counts independent of search/selection, a usable enabled-run action with no selected rows, execution of hidden enabled rules in list order with Stop Execution, exclusion of disabled selected/shared rules, preserved search/selection/flags/rule bytes, mixed shared-Inbox/local-folder processing and the unchecked single-folder scope. Production shared state remains current afterward. Actual screenshots `test-results/filter-run-ux156-check-shared-list.png` and `test-results/filter-run-ux156-check-shared-run.png` were inspected. The 147-check result includes successful seed/restart exits in isolated application copies. During harness development, the column-width assertion was corrected to use the native font size, and enabled fixtures were set to manual-only triggers so inserting synthetic messages could not run incoming rules before the button was tested. This remains offline POP manual-execution evidence, not network delivery or new ESR/platform qualification.

### Remaining qualification

1. Install the production XPI in a disposable profile and manually exercise its right-click menus, manager tab and disable/re-enable lifecycle, including multiple mail windows and long/many filter names. Automated integration uses the same runtime files plus a test-only Experiment, not an installed marketplace package.
2. Deliver actual mail through enabled native incoming filters and verify all intended actions/triggers, plus manual execution on connected IMAP Inboxes. Existing messages are never run automatically by shared synchronization; manual-run tests explicitly process synthetic offline POP messages.
3. Run the native/UI suites on Windows and Linux and rerun the new native-list/manual-run/sidebar cases on ESR 140/153. macOS covers normalized aliases and physical hard links. On macOS/Linux, ambiguous file metadata is disambiguated through the system’s synchronous `/bin/test -ef` identity check; when that check is unavailable, the adapter blocks ambiguous files. This path is verified on macOS only.
4. Validate interactions with third-party filter backends/terms/actions and platform-specific native dialogs before broad deployment. Unsupported rules and nonstandard backends are deliberately blocked.

### Test-runner incident and correction

An early macOS sandboxed launch aborted during application registration before the harness ran. Its report identified the Python-launched test process; the normal Thunderbird process remained running. The runner now rejects that sandbox before profile creation or launch.

A later direct launch of the installed application encountered its pending Mozilla update. Local macOS logs identify `org.mozilla.updater`: at **14:29:46 EDT on September 16**, it registered `/Library/LaunchDaemons/org.mozilla.updater.plist` and its privileged helper. The daemon was removed about two seconds later; background registration was removed at 14:30:03. The installed application changed from 155.0.1 to 156.0. This unintended application-update side effect explains the Thunderbird installation prompt and Login Items notification; it was not a new add-on dependency. No claim is made that the installed application remained unchanged throughout development.

The correction isolates the application as well as the profile: copy the bundle, exclude both updater executables, set DisableAppUpdate/DisableTelemetry policies, ad-hoc sign/verify only that temporary copy, and launch it with `--no-remote` and a fresh marked profile. The source application is never modified by the corrected runner. Tests reject stale results, nonzero exits and timeouts and terminate only the child they launched. Both profile and copied application are removed afterward. Runner tests verify these boundaries.

No normal-profile accounts/messages/filters were used for feature tests. No commit, push, publication or 1.2.0 installation into the normal profile was performed. Logs retain native synthetic-folder notification and headless/shutdown diagnostics; all listed assertions and process exits passed.

## Historical checkpoints

**Shared-filter model — September 16, 2026 (Step 2)**

`lib/shared-model.js` implements the portable model without browser storage, native-list access, or account writes. It is not referenced by the manifest or included in the production XPI. Version 1.1.0 runtime behavior is unchanged.

- `npm run check` passes, including the new model's syntax check.
- `node --test tests/shared-model.test.cjs`: **32 model checks** pass. `npm test`: **65 total Node checks** pass, including the 33 existing checks.
- Coverage includes all 13 typed actions; sharing versus sender-add eligibility; exact Unicode/byte-string ownership handling; account binding and duplicate markers; deterministic SHA-256 and persistent-list fingerprints; explicit folder slots and reordered actions; corrupt/future storage preservation; verified after-state consistency; UTF-8 intent limits with checkpoint capacity reserved; explicit repair versus ordinary retry; missing/conflicting replicas; partial success and JSON restart recovery; stale operation results; immutable inputs across an asynchronous digest; and retaining members until detach cleanup is verified.
- These tests use plain data in an isolated JS context and independent digest vectors. They establish model behavior, not storage durability, native account writes, UI behavior, or end-to-end synchronization. Those remain Steps 3–7.
- `git diff --check` passes. Thunderbird was not launched for Step 2. The native results below are from Step 1 and were not rerun for this pure-model change.

**Shared-filter prerequisites — September 16, 2026 (Step 1)**

Plan 001 now uses baseline `45502831acd1e96d2d35343c0e88e28cdfafde68`, version 1.1.0, and targets 1.2.0 for the future complete feature. Step 1 is test-only; production synchronization, the manager, and shared sender actions are not implemented.

- At the Step 1 checkpoint, production syntax checks and all **33 existing Node checks** passed.
- `npm run build` passes. Inspection of the actual 1.1.0 XPI confirms every packaged file matches baseline runtime bytes, with no native test Experiment, fixtures, scripts, or plans included. Shared probes do not change the shipped add-on. Harness syntax checks and `git diff --check` also pass.
- `python3 tests/native_runner_test.py`: **7 checks** pass without starting Thunderbird. These verify marked-profile enforcement, stale-result rejection, timeout/crash handling, explicit profile isolation, visible mode, and the macOS sandbox guard.
- `python3 scripts/test-thunderbird.py --binary /Applications/Thunderbird.app/Contents/MacOS/thunderbird --shared --output test-results/shared-native-check.json`: **74 native checks** pass on **155.0.1**, including 24 existing checks and 50 shared prerequisites. Both the initial process and a fresh restart process exited successfully.
- New native checks cover distinct IMAP/POP rules files; physical path aliases and deferred POP rejection; single/OR/AND/ALL terms with quotes, parentheses, Unicode and a configured header; all 13 planned action types and action order; explicit destinations; independent mutable objects; ownership-description bytes; native editor acceptance; detached cancel/close/accept; open manager/editor detection; replacement/rollback preserving unrelated entries, temporary entries and logging; private inspection of missing/empty/old/corrupt files; and restart readback.

The native parser can silently accept a truncated attribute. Inspection therefore reserializes only its private scratch copy and rejects changed bytes. Exact-byte comparison is conservative: manually formatted files may need an ordinary Thunderbird save before they can be shared. The native description field is an ACString byte string; the fixture explicitly encodes UTF-8 descriptions before appending ASCII ownership markers. The fixed bundled helper is loaded using Thunderbird's Experiment-loader options, not an arbitrary caller URL.

Evidence: `test-results/shared-native-check.json` and `.log`; the `.png` remains the existing tag-editor screenshot. The dialogs were driven programmatically in headless mode. ESR 140/153, visible human review, and incoming-message execution were not tested. Action serialization does not prove every account/trigger compatibility combination. Logs retain a native folder-notification error during synthetic account setup and headless/shutdown diagnostics; all asserted checks and both process exits passed.

The initial sandboxed macOS launch aborted in `_RegisterApplication` with SIGABRT before producing harness results. Its report identified the Python-launched test instance; the normal Thunderbird process remained running. The runner now refuses this sandbox before profile creation or app launch. Successful native runs used approved execution outside that sandbox and only fresh marked disposable profiles.

**Native tag creation — version 1.1.0**

September 16, 2026 — version 1.1.0, creating tags in the native filter editor.

**Checks passed at that checkpoint**

- Production JavaScript syntax checks and 33 Node.js checks. The new checks cover startup isolation, one-time listener registration, already-open/loading editor attachment, cleanup on disable, and reinitialization. These lifecycle checks use mocks.
- 24 checks inside a real **Thunderbird 155.0.1** process in a fresh, offline, disposable profile, including the 13 existing sender/filter checks below.
- Real filter and tag dialogs verified blank-name handling, duplicate-name rejection, cancellation, tag name/color creation, automatic key selection, preservation of other rows and other open editors, unsaved-filter preservation, added/changed/removed action rows, native filter acceptance, saved-rule reload, and keeping a created tag after cancelling the filter edit.
- The native layout check confirms the button is visible beside the dropdown. The captured chrome screenshot was inspected: both tag actions have a visible **New Tag…** button, with the action selectors and row controls intact.

Historical evidence is in `test-results/native-check-1.1.0.json`, `.log`, and `.png`. The tag-action reload uses a scratch copy of the disposable profile's rules file. The native runner packages the production files with test-only additions; `npm run build` excludes those additions from the installable XPI.

The new feature has runtime evidence on 155.0.1 only. ESR 140/153 and interactive disable/re-enable with an open tag dialog still need runtime checks. The earlier source inspections below apply to the original sender feature. No normal user profile was opened or changed.

**Original sender feature**

September 12, 2026 — initial implementation of the revision 2 plan.

**Automated checks passed**

- JavaScript syntax checks for the production background and Experiment.
- 31 Node.js checks against the production code: eligibility, preservation of original term references/actions/settings, batch deduplication, operator identity, rollback after append/save failures, retry, target revalidation, dialog window routing, pagination, account restrictions, domain settings, invalid selections, menu callback failures, overlapping builds, stale clicks, and hide-before-click ordering.
- 13 checks inside a real **Thunderbird 155.0.1** process using a fresh, offline, disposable profile: production schema/namespace loading, native eligibility, batch return values, saved-rule reloads, action/settings preservation, From matching, duplicate file no-ops, real file-save failure, live rollback, successful retry, and localization substitutions.

The native save-failure fixture points at a path whose parent is an existing regular file. The expected save exception occurred, the original file stayed unchanged, the live term list was restored, and retry saved exactly one new condition. A missing parent directory alone did not reliably force failure. The test fixture uses `InboxRule | Manual`; the broader `Incoming` constant also contains legacy script filter bits and is not a valid fixture type for this persistence test.

The `Is` comparison was checked against an exact mailbox, a longer address/domain, and a display name exactly equal to the requested address. The display-name case matches in Thunderbird and is documented in the README.

**Compatibility evidence**

| Version | Evidence |
|---|---|
| 140 ESR | Relevant API/term/editor source inspected at `THUNDERBIRD_140_0esr_RELEASE`; runtime testing pending. |
| 153 ESR | Relevant API/term/editor/persistence source inspected at `THUNDERBIRD_153_0esr_RELEASE`; runtime testing pending. |
| 155 release | Installed application APIs inspected and native checks passed on runtime-reported version 155.0.1. |

The manifest range permits 140 through 155. It is not evidence that every intervening release or platform was tested.

**Manual checks still needed**

1. Install the production XPI in disposable profiles for ESR 140 and ESR 153 and run the native harness against those installed binaries.
2. Inspect the actual right-click menu layout and checkbox behavior, including many/long filter names, supported disabled filters, and the domain toggle.
3. Exercise New/Manage dialogs in two windows and verify window ownership. Verify native context behavior for external `.eml` messages; outside the message-list context the entry can be absent.
4. Test POP global inbox, IMAP folders, unified folders, and saved searches spanning accounts. Confirm target filter ownership after moving messages between accounts.
5. Receive mail through an enabled incoming filter and verify its actual action without restarting. The automated native harness verifies saved conditions and native term matching, not network delivery or the full incoming-mail pipeline.
6. Edit the same filter from an already-open native editor, then reopen the manager and inspect both changes. Repainting an open manager is outside v1.
7. Disable, re-enable, and restart with the production add-on, and inspect OS notifications and error-console output in normal interactive use.

No existing user profile, account, message, or filter was used for testing. No commit, push, or publication was performed. The supplied planning document was preserved.
