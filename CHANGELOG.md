# D-MAPPER Changelog

D-MAPPER follows **Semantic Versioning** (`MAJOR.MINOR.PATCH`).

- **MAJOR**: incompatible/breaking behavior or stored-data changes that cannot be migrated.
- **MINOR**: backward-compatible features or significant user-facing enhancements.
- **PATCH**: backward-compatible fixes and maintenance changes.

## 1.6.0
- Removed the **Real → Sanitized / Sanitized → Real** direction dropdown.
- The left pane is now **REAL** and the right pane is now **SANITIZED**; both are editable.
- Pasting or typing real data on the left sanitizes it into the right pane; pasting sanitized data on the right maps it back to real in the left pane.
- Changing rules, rule sets, or the All Rules toggle re-converts from the pane that was edited last.
- Regex rules are now skipped when mapping Sanitized → Real (they cannot be reversed); tooltips on the Regex checkbox and the Regex ALL buttons explain this.
- The pane you type or paste into gets a red outline and a "please check" note if it appears to contain data of the other kind (sanitized values in REAL, or real values in SANITIZED). The text is still converted, so you can verify it yourself.
- Added copy and line-wrap icons in the top-right corner inside each REAL and SANITIZED box. The wrap icon toggles soft line wrapping for that box (on by default) and the copy icon copies all of its text (replaces the earlier Copy All button above the boxes).
- Added an optional **History** toggle (off by default) with a single ↶ / ↷ undo/redo button pair for the whole page and Ctrl+Z / Ctrl+Y (Ctrl+Shift+Z) shortcuts. Changes to the REAL and SANITIZED boxes share one chronological stack, so undo reverts the latest change in whichever box it was made. Every keystroke or paste is one step. History is kept only in memory of the current window, so each window has its own history and it is lost on close or reload.
- Added a developer panel that shows the live history stack (entries, current undo position, tracked pane values) with Copy JSON and Console buttons. It only appears when the page is opened with `?dev=1`; `window.dmapperDev.snapshot()` returns the same data. Every stack entry (and the "Start" row) has a **Jump** button that moves the history to that position and re-runs the entry's action; `window.dmapperDev.jump(n)` does the same from the console.

## 1.5.1
- Replaced the cycling **Privacy** button with a direct P0/P1/P2 dropdown.
- Prevents sensitive names and values from being briefly exposed when moving from P2 back to P1.
- Keeps the existing privacy behavior and persisted privacy-mode setting unchanged.

## 1.5.0
- Added **Backup All Rules** to download the complete rules configuration in one JSON file.
- Added **Restore Backup** to upload and restore a full D-MAPPER backup after validation and an in-app confirmation.
- Backups include Default Rules, every named rule set, the currently selected rule set ID, and the global All Rules state.
- Restoring a backup replaces the current rules configuration while leaving editor INPUT/OUTPUT text untouched.
- Backup files contain the original unmasked names and mapping values even when Privacy mode is active.
- Added a timestamp to backup filenames to make multiple snapshots easy to keep.

## 1.4.2
- Fixed privacy-mode fields so sensitive values remain fully editable while masked.
- Switched the selected rule-set name field in Privacy 1 and Privacy 2 to the browser's native password-field masking.
- Switched Privacy 2 Real Value inputs to the same native password-field behavior.
- Removed custom masking behavior; masking glyphs and temporary reveal behavior now follow the browser and operating system.
- Privacy mode does not alter the underlying rule-set names or mapping values.

## 1.4.1
- Added **Delete All Rule Sets** to remove all selectable rule sets while keeping Default Rules intact.
- Replaced native browser confirmation for **Delete Rule Set** with an in-page D-MAPPER confirmation dialog.
- The same styled confirmation dialog is used for bulk rule-set deletion.
- D-MAPPER can now run with Default Rules only when no selectable rule set exists.

## 1.4.0
- Added a three-state **Privacy** control for presentations and screen sharing.
- **Privacy 1** masks visible rule-set names as `********`.
- **Privacy 2** also masks left-side **Real Value** rule entries as `********`.
- Uses a fixed mask so original name/value lengths are not exposed on screen.
- Masks rule-set names across tabs, the selected-name field, statistics, collapsed summaries, confirmations, tooltips, and download filenames.
- Keeps original rule-set names and mapping values unchanged in local storage and JSON exports.

## 1.3.1
- Added the D-MAPPER icon to the application header.
- Added browser-tab favicon assets (`favicon.ico`, 32 px and 64 px PNG variants).
- Added an Apple touch icon for pinned/mobile shortcuts.
- Added the project icon to the GitHub README.
- Kept application behavior and persisted-data formats unchanged.

## 1.3.0
- Renamed the application from **X-Mapper** to **D-MAPPER**.
- Set the product subtitle to **Bidirectional Data Mapping**.
- Prepared the standalone HTML for GitHub Pages (`index.html`) with application/description/theme metadata.
- Changed newly exported JSON filenames and format identifiers to the `d-mapper-*` namespace.
- Added migration support for prior X-Mapper browser storage keys.
- Fixed match statistics so each match is counted once.
- Added the MIT License for the GitHub release.

## 1.2.0
- Added collapsible **Rules & Controls**.
- Collapse state is persisted locally.
- INPUT and OUTPUT remain side by side.
- Added explicit application version metadata and separated app versioning from persisted-data/file-format schema versions.

## 1.1.0
- Added global enable/disable for all rules.
- Added independently managed **Default Rules**.
- Added multiple selectable rule sets, with one selected at a time.
- Added create/delete/rename operations for rule sets.
- Added independent Default Rules upload/download.
- Added Selected Rule Set upload/download.
- Reduced header height.

## 1.0.0
- Initial release under the original **X-Mapper** name.
- Single mapping list with enable, regex, case-sensitive matching, reorder, import/export, and Real ↔ Sanitized conversion.
