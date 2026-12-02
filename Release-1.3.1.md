**A polish release for the lorebook and portrait tools.** v1.3.1 (1 December 2026) ships no format changes; existing CHARX, JSON and PNG cards keep working.

## What changed

### Lorebook

- **Duplicate** now sits next to the selected entry's delete button and copies **that** entry, not the last one in the list. The copy keeps its activation rules, starts with an empty name, keys and text, and lands directly below the source.
- The **lorebook name** is shown as a small chip under the **Lorebook** header, including for books with zero entries. Editing the name still happens in **Book settings**.

### Portraits and images

- **Resize portrait** no longer fails with “The portrait could not be opened”. Portraits are decoded by the browser instead of a helper the image library does not export.
- **Use this size** is disabled while the untouched **Original** target is selected, so a dead `blob:` URL can no longer be written into the cached portrait.
- Portrait and asset resizing now **centre-crop** to the 16 px grid instead of stretching. The aspect ratio is preserved (previously up to ~0.7% distortion).

### Mobile

- The **All sections** sheet keeps its search field height on short screens.
- The closing hint stays pinned to the bottom on tall screens.

## Why it matters

The duplicate fix is the one to notice: writers can now branch a variant from the entry they are actually looking at, with keys and text cleared but activation rules intact. See [Lorebook editor](Lorebook-Editor).

The portrait fixes remove a failure that could block PNG export for cards with large or unusual portraits.

## Upgrading

- No migration is required. Cards saved by 1.3.0 open unchanged.
- If a portrait resize failed before, open the portrait dialog and retry; the original file is intact.
- Re-export any card whose portrait you resized with an earlier version if the aspect ratio mattered.

## Full details

- [Changelog](https://github.com/bigsombar/character-card-studio/blob/main/CHANGELOG.md)
- [GitHub release](https://github.com/bigsombar/character-card-studio/releases/tag/v1.3.1)

## Related

[Lorebook editor](Lorebook-Editor) · [Assets and media](Assets-and-Media) · [Known limitations](Known-Limitations) · [Home](Home)
