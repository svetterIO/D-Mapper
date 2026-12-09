<p align="center"><img src="assets/d-mapper-icon.png" alt="D-MAPPER icon" width="88"></p>

# D-MAPPER

**Bidirectional Data Mapping**

D-MAPPER is a standalone, client-side HTML utility for reversible value mapping. It replaces real values with aliases or sanitized values and can restore them later using the same rules.

## Features

- independently managed **Default Rules**
- multiple named **Rule Sets**, with one selected at a time
- automatic two-way conversion between **REAL** and **SANITIZED** panes
- per-rule enable/disable, regex, and case-sensitive matching
- global **All Rules** toggle
- three-level **Privacy** mode for presentations and screen sharing
- single rule-set deletion and **Delete All Rule Sets**
- styled in-app confirmation dialogs for destructive actions
- JSON import/export for Default Rules and individual rule sets
- **Backup All Rules** and **Restore Backup** for the complete rules configuration
- side-by-side editable **REAL** and **SANITIZED** panes
- optional **History** (off by default) with one undo/redo (↶ / ↷, Ctrl+Z / Ctrl+Y) over changes in both boxes, kept only in the current window
- collapsible **Rules & Controls**
- browser-local state using `localStorage`
- no server-side runtime or build process required

## Demo

![D-MAPPER demo](assets/d-mapper-demo.gif)

The demo shows the basic workflow: define mappings, convert **Real → Sanitized**, reverse them with **Sanitized → Real**, and temporarily disable all rules for passthrough.

## Usage

Open `index.html` in a modern browser or use the hosted D-MAPPER page.

1. Add mappings to **Default Rules** or create a named rule set.
2. Enter the real value on the left and its sanitized replacement on the right.
3. Paste real data into **REAL** (left) to get the sanitized version in **SANITIZED** (right).
4. Or paste sanitized data into **SANITIZED** (right) to get the real data back in **REAL** (left).
5. Copy the converted text from the other pane.

Default Rules are always available in addition to the currently selected rule set.

## Privacy modes

The **Privacy** dropdown provides direct selection between three modes:

- **P0 · Off** — rule-set names and Real Value entries are shown normally.
- **P1 · Hide names** — rule-set names are hidden; the editable rule-set name field uses the browser's native password mode.
- **P2 · Hide names + values** — rule-set names remain hidden and left-side **Real Value** fields also use native password inputs.

Direct selection prevents sensitive information from being exposed when moving from P2 back to P1. Privacy mode changes only what is displayed. The original values remain unchanged in browser storage and exported JSON files.

The exact masking glyph and temporary character-reveal behavior depend on the browser and operating system.

## Rule sets

**Default Rules** are independent from named rule sets and are applied together with the currently selected rule set.

Named rule sets can be created, renamed, selected, imported, exported, or deleted. **Delete All Rule Sets** removes all named rule sets while keeping Default Rules intact.

## Backup and restore

**Backup All Rules** downloads the complete D-MAPPER rules configuration as a single JSON file, including:

- Default Rules
- all named rule sets
- the selected rule set
- the global All Rules state

**Restore Backup** validates a D-MAPPER backup and asks for confirmation before replacing the current rules configuration.

Backups contain the original, unmasked rule-set names and mapping values. Treat backup files as sensitive data.

REAL and SANITIZED text are not included in backups.

## Local data

D-MAPPER performs all mapping in the browser. Rule data and UI state are stored in browser `localStorage`, and JSON files are read and written using browser APIs.

Do not commit confidential mapping data or backup files to a public repository.

## License

D-MAPPER is released under the **MIT License**. See [`LICENSE`](LICENSE).
