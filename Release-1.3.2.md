**A new home on the web.** v1.3.2 (2 December 2026) moves the production app to **https://character-card-studio.cc**, makes the wiki discoverable from inside the editor, and refreshes the project page.

## The new address

| | |
|---|---|
| **Production** | **https://character-card-studio.cc** |
| **Legacy host** | `character-card-studio.bigsombar.workers.dev` — still online temporarily |
| **DEV build** | https://bigsombar.github.io/character-card-studio/ — unchanged, `noindex` |

Canonical, Open Graph, Twitter and JSON-LD URLs, `robots.txt`, `sitemap.xml`, the package homepage, the README button and the release footer now point at `character-card-studio.cc`.

> [!WARNING]
> **Your local projects do not move with the domain.** Browser storage is scoped to the origin, so cards saved on the old Workers address will not appear on the new one. Open the old address, export each card as CHARX or JSON, then import it on the new domain. Do this before the legacy host is retired.

The old hostname will be turned off the day after the move. After that, only `character-card-studio.cc` is available.

## More visible documentation

- The desktop section rail now has an explicit **Wiki** button with a book icon.
- The mobile **All sections** sheet has a **Help → Wiki** row.
- Both open the [user wiki](Home) in a new tab.
- The README now links the wiki in its hero, navigation row and documentation table, and the landing page was rewritten with current screenshots and a shorter feature summary.

## Metadata and polish

- The project license metadata in `package.json` now matches the repository license: `AGPL-3.0`.
- The README licence section and badge say `AGPL-3.0`.
- The README drops the old `Alt`+`1`–`9` hint and the duplicated intro block.

## Upgrading

1. On the old Workers address, open each project and **Export → CHARX** (or V3 JSON with media inlined).
2. Open https://character-card-studio.cc and import the files.
3. Re-enter linked-media proxy consent and re-pin mobile dock sections if you used them; those preferences are also origin-scoped.
4. The old address remains usable for this migration window.

No card format changed. Existing CHARX, JSON and PNG files import normally.

## Full details

- [Changelog](https://github.com/bigsombar/character-card-studio/blob/main/CHANGELOG.md)
- [GitHub release](https://github.com/bigsombar/character-card-studio/releases/tag/v1.3.2)

## Related

[Quickstart](Quickstart) · [Privacy and local data](Privacy-and-Local-Data) · [Exporting cards](Exporting-Cards) · [Home](Home)
