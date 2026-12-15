# First-launch consent handover

PR #7 (`improve/title-collection-startup-override`, head `a047ee5`) makes tracking wait for
consent given once per install on the welcome screen. This page lists what that change does not
prove by test, so it can be checked and fixed on Windows. Nothing below counts as verified unless
it says how.

## What is verified

- At `a047ee5` on macOS with the pinned 1.97.1 toolchain: `cargo fmt --check`, `cargo clippy
  --workspace --all-targets -- -D warnings`, `cargo test --workspace` (379 passed, 0 failed) and
  `cargo xtask quality` all pass. The PR's CI run (clippy and tests on `windows-2025`) passed at the
  same head.
- Automated tests in `crates/openmanic/src/composition.rs` pin the consent logic below the UI:
  - a fresh store starts with tracking blocked and writes nothing;
  - a stored consent opens the gate, and startup never rewrites it;
  - the expected revision follows whether a settings row exists;
  - a failed write records its reason and leaves tracking off;
  - a retry succeeds and clears the failure;
  - a settings save before consent creates the row and keeps tracking off;
  - Accept changes only the consent revision.

  A hand mutation pass over that logic (10 mutants) was caught by these tests.
- On Windows on 2026-12-06, at the same tree as `5f4c18d`:
  - A fresh store showed the welcome card with both buttons and wrote no settings row.
    Foreground observations were rejected with "Blocked: tracking is not enabled."
  - After Accept, `user_settings` held `first_launch_consent_revision = 1` and tracking started.
  - A second launch showed no card and tracking ran.

## Untested

### 1. The final head has not run on Windows

`a047ee5` came after the Windows run. It adds tests and moves the Accept snapshot into
`onboarding_accepted_settings`. No behavior change is intended, but the manual flow has only run
on `5f4c18d`'s tree.

### 2. Card placement has no automated test

`render_onboarding` is the first call inside the dashboard `ScrollArea`, because that scroll area
is not auto-shrunk and takes all remaining height. No test renders the UI, and the workspace has no
egui test harness. If the call moves back outside the scroll area, every test still passes and a
fresh install never sees the card. Only the manual check guards this.

### 3. Welcome screen wiring

The tests call `process_settings_replacement` and `settings_expected_revision` directly. Nothing
drives `render_onboarding` or `queue_onboarding_acceptance`, so these are untested:

- taking a recorded failure, which ends the "Saving your local tracking choice..." state;
- the failure banner and its retry;
- the queue-full message ("the save could not be queued");
- "Open settings instead" navigating without consenting.

The failure banner and retry were not tried manually either.

### 4. A settings save before consent, then Accept

The pieces are tested separately. The full path has not run on Windows: "Open settings instead",
change a toggle, "Save settings", return to Today, Accept. Expected: the toggle survives, the
consent revision becomes 1, and there is no revision conflict.

### 5. Stores created by main

On main, the safe defaults carried consent revision 1 with window titles on, so a fresh store got
no settings row. Startup rewrote any stored row with consent 0 or titles off back to consent 1
with titles on. Expected from reading the code, not run against a real store from main:

- If settings were never saved, there is no settings row. The store now shows the welcome card,
  and tracking stops until Accept.
- If settings were saved, the row has consent revision 1. Tracking continues and there is no card.
  Titles keep whatever the row holds, which is on unless titles were turned off after main's last
  startup.

### 6. Behavior before consent that nobody has looked at

- Header tracking button: `set_header_tracking_enabled(!self.tracking_paused)` ignores consent. So
  before Accept, the header probably shows tracking as active while every observation is
  rejected. This is likely wrong and has not been checked on screen.
- Closing the window: the close-to-tray check uses `consent_revision() > 0 &&
  start_tracking_automatically()`. With no consent, closing begins a full quit instead of hiding to
  the tray. That may be intended, since nothing runs in the background, but nobody has observed it.
- Tray Pause and Resume: the evidence sink (`RuntimeEvidenceSink::try_publish`) still checks the
  tracking gate, so Resume should not start recording. Not observed.

### 7. Settings-screen save results

- After consent, `render_onboarding` returns early, so nothing reads the failure slot. A failed
  "Save settings" write is recorded and never shown.
- A settings save that cannot be queued shows nothing.
- Before consent, a failed settings-screen save shows on the welcome banner as "Saving your choice
  did not go through". That banner names the wrong action.

### 8. A poisoned settings lock after a successful write

If `settings_snapshot` is poisoned when a write succeeds, `process_settings_replacement` returns
early and records no failure. The row flag, tracking gate and snapshot are left as they were. The
welcome screen then stays on "Saving your local tracking choice..." until restart. Getting there
first needs a panic while that lock is held. No test covers it.

## Manual check on Windows

Repeat the 2026-12-06 run at the final head, then add items 4 and 6:

1. Launch OpenManic against an empty data directory. Expect the welcome card at the top of Today,
   with both buttons. Expect `SELECT count(*) FROM user_settings` on `openmanic.sqlite3` to return
   0. Advanced tracking diagnostics should show "Blocked: tracking is not enabled."
2. Choose "Accept defaults and start tracking". Expect `first_launch_consent_revision` to be 1, and
   tracking delivery to be accepted.
3. Relaunch. Expect no card, with tracking running.
