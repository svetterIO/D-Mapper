<p align="center"><img src="assets/d-mapper-icon.png" alt="D-MAPPER icon" width="88"></p>

# D-MAPPER

**Bidirectional Data Mapping**

D-MAPPER is a standalone, client-side HTML utility for reversible value mapping. It is designed for cases where real values need to be replaced by aliases or sanitized values and restored later.

## Features

- independently managed **Default Rules**;
- multiple named **Rule Sets**, with one selected at a time, plus single-set and bulk deletion;
- **Real → Sanitized** and **Sanitized → Real** processing;
- per-rule enable/disable, regex, and case-sensitive matching;
- a global **All Rules** toggle;
- three-level **Privacy** mode for screen sharing, masking rule-set names and optionally left-side Real Value entries;
- in-app confirmation dialogs for destructive rule-set actions;
- JSON import/export for Default Rules and selected rule sets;
- one-click **Backup All Rules** and **Restore Backup** for the complete rules configuration;
- side-by-side **INPUT** and **OUTPUT** panes;
- collapsible **Rules & Controls**; and
- browser-local state using `localStorage`.

No server-side runtime or build step is required.

## Demo

![D-MAPPER demo](assets/d-mapper-demo.gif)

The demo shows the basic workflow: define mappings, convert **Real → Sanitized**, reverse them with **Sanitized → Real**, and temporarily disable all rules for passthrough.

## Try it locally

Open `index.html` directly in a modern browser.

## Publish with GitHub Pages

This repository is already arranged for GitHub Pages. The site entry point is the unversioned `index.html` in the repository root.

Repository: `https://github.com/svetterIO/D-Mapper`

For deployment:

1. Push these files to the repository's `main` branch.
2. In GitHub, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select branch **main** and folder **/(root)**.
5. Click **Save**.

The project Pages URL is expected to be:

`https://svetterIO.github.io/D-Mapper/`


## Versioning

D-MAPPER uses Semantic Versioning: `MAJOR.MINOR.PATCH`.

Current release: **v1.5.1**

Recommended release convention:

- Git tag: `v1.5.1`
- GitHub Release title: `D-MAPPER v1.5.1`
- GitHub Pages entry point: `index.html`
- Optional version-pinned release asset: `d-mapper-1.5.1.html`

The Pages filename should stay `index.html`; the application version is stored inside the application and in the Git tag/release metadata.

## Privacy

D-MAPPER performs mapping locally in the browser. Rule data and UI state are stored in browser `localStorage`, and imported JSON files are read using browser APIs. There is no server-side processing in D-MAPPER itself.

For presentations or screen sharing, the **Privacy** dropdown lets you select one of three modes directly:

- **OFF**: show rule-set names and mapping values normally.
- **P1**: mask visible rule-set names; the editable rule-set name field uses the browser's native password mode.
- **P2**: keep rule-set names masked and also switch left-side **Real Value** entries to native browser password fields.

Direct selection avoids passing through P0 when moving from P2 to P1, so sensitive values are never briefly exposed just to change privacy level. Privacy mode only changes what is displayed. In P1/P2, the selected rule-set name remains editable through a native password field. In P2, Real Value fields use the same native browser password behavior. The exact masking glyph and any temporary reveal behavior therefore depend on the browser and operating system. The original rule-set names and mapping values remain unchanged in local storage and exported JSON content.

**Backup All Rules** always exports the original, unmasked rule-set names and mapping values. **Restore Backup** validates that full-backup format and, after an in-app confirmation, replaces Default Rules, all rule sets, the selected rule set, and the global All Rules state. Treat backup files as sensitive data.

Do not commit real confidential mapping data to this repository. GitHub Pages content is intended to be published as a website.

## License

D-MAPPER is released under the **MIT License**. See [`LICENSE`](LICENSE).
