# Shajarat al-Khalq — a radial map of creation

`index.html` is a self-contained cinematic interface for the family tree of
creation: every kind of created being named in the Qur'an and the authentic
hadith, with each race or kind on its own branch.

Open it directly in a browser — no server, no build step, no dependencies
beyond the Google Fonts link (which degrades gracefully to system serif /
Arabic serif when offline).

## What is on screen

| Region | Contents |
|---|---|
| Centre | *All Creation* (الخلق) — the root, drawn as a gold eight-point sigil |
| Ring 1 | The nine branches (first creations, seen cosmos, unseen realms, angels, jinn, mankind, animals, plants, pairs) |
| Rings 2–5 | Descendants. Labels appear as space allows; hover any dot to reveal it |
| Right panel | Name (English + Arabic), note, verified Qur'an and hadith citations, children |
| Bottom left | Branch legend — click to fly into a branch |
| Bottom centre | Breadcrumb back to the root |
| Top | Search across names, Arabic, notes and references |

## Interaction

- **Click** a node — opens its panel. **Double-click** — re-roots the map on it.
- **Drag** to pan, **wheel / pinch** to zoom, **+ −** keys or the buttons.
- **Search** `jinn`, `الجن`, `Jibril`, `2:255`, `Bukhari 3326`.
- **Esc** closes the panel, then steps one level back toward the root.
- Labels stay at a constant screen size; those that would collide are hidden
  automatically and return as you zoom in.
- Every node has a deep link (`index.html#vi-mankind`), so individual
  branches can be shared or bookmarked.
- Respects `prefers-reduced-motion`.

## How the sources were checked

The build script re-reads `../Quran_DB.csv` and refuses to emit the page if a
single verse reference is missing. Every Qur'anic citation in the tree is
therefore resolved, and its Arabic text plus English translation are embedded
so the panel can display the verse itself.

- 84 nodes, **465 ayat** verified at build time, **52 hadith citations**.
- Hadith numbers follow the standard printed numbering (Bukhārī — Fatḥ al-Bārī;
  Muslim — ʿAbd al-Bāqī; Abū Dāwūd; Tirmidhī; Musnad Aḥmad). The local hadith
  datasets (`../hadith/*.json`) use a different, sequential numbering, so they
  were used to confirm that each cited hadith exists and says what the node
  claims — not to re-number the citations.
- Where the scholars differ on an ordering, a name, or a grading, the node says
  so rather than choosing silently. Nothing is asserted beyond what the texts
  state.

## Regenerating

```bash
python3 build_tree.py
```

Edit the `TREE` structure at the top of `build_tree.py`; the page is written to
`index.html`. The generator fails loudly on an unresolvable verse.

## Files

| File | Purpose |
|---|---|
| `index.html` | The interface (generated, self-contained, ~216 KB) |
| `build_tree.py` | Data + generator + verse validation |
| `Family Tree of Creation … .md` / `.html` | Original source document, untouched |
