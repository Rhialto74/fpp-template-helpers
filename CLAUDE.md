# CLAUDE.md

Context for working on this repo. Read before changing anything.

## What this is

Tools for a quilt pattern designer (not a programmer) who draws foundation paper piecing (FPP)
templates in Adobe Illustrator and publishes patterns as Word documents built from her company
template. Sections are often larger than a printable page, so they must be split onto letter-size
sheets that the quilter prints at true size, trims, tapes together and then cuts out.

- `src/illustrator/MakeFPPTemplates.jsx` – the Illustrator helper (ExtendScript).
- `src/illustrator/AddFabricSwatches.jsx` – second Illustrator helper: folder of fabric pictures -> pattern swatches.
- `src/word/AddTemplateSheets.bas` – the Word helper (VBA module named `FPPSheets`).
- `docs/FPP-Template-Helpers-Guide.html` – the end-user guide, published by GitHub Pages (main, `/docs`)
  at https://rhialto74.github.io/fpp-template-helpers/FPP-Template-Helpers-Guide.html
  (`docs/index.html` redirects there). Pushing to main updates it. Keep it in plain language: no
  "script", "macro", "JavaScript" or "VBA" jargon beyond file names. It covers the software only;
  the designer is the expert on sewing/assembly, so don't add quilting instructions.
- Legacy versions in `legacy/` folders are kept for reference only.

## Domain rules (get these right)

- FPP is sewn from the printed side, so the printed template is the MIRROR of the finished front.
- The block is symmetrical: the right half is the left half flipped. The designer's section files
  (e.g. `Group A-Right Image-LABELED.ai`) show the **RIGHT half as seen on the quilt front**.
  Therefore: **Right templates = mirrored artwork; Left templates = artwork as drawn.**
  The dialog asks which half the artwork shows (default RIGHT) and the code derives the rest.
- Not every template is a Left/Right pair (e.g. a single HST shape). The dialog's third choice, "ONE
  template", builds one side named "Template", printed exactly as drawn (no mirroring, no L/R letters).
  Titles `<Section> - Template (Sheet n of N)`, folder `<Section> - Template`; Word needs nothing new.
- When mirroring, every TextFrame is flipped back in place so labels read normally.
- Mirroring flips shapes but NOT their pattern (texture) fills (`resize(-100,100,true,false,...)`): exported
  PNGs drew flipped fine-line patterns (grid, star grid) far lighter, so mirrored sheets' colours 1 and 4 looked faded.
- Patch labels look like `A-1 (Color 2)`. On Left/Right sets they ALWAYS get the side letter: `A-1L` on Left
  sheets, `A-1R` on Right sheets (`addSideLetter`; no option). The letter is inserted after the patch number's
  last character so mixed formatting survives; `A-1R` is not doubled. Single templates are left as they are.
- Sheet labels say "Sheet 3 of 7" – deliberately NOT "A1/B2" style, which would clash with patch labels.
- All text the Illustrator helper adds (sheet labels, join notes, map) uses Gadugi Regular.
- Working area defaults to 7.25 x 8.75 in (fits her Word template between header and footer); glue
  strip 0.5 in. Join notes are 8.5pt; `joinText` picks the long or short wording by what fits at that size. The sheet carrying the glue strip gets a dashed line + circles + "Sheet N goes
  here"; the neighbour gets a solid trim line + the same circles + "Trim on this line, lay over Sheet M".
- The 1-inch graphic (`1 Inch.ai`) goes on every sheet in an empty spot, never on the assembly map
  (the map is not to scale). A sheet completely covered by the template gets none; the closing
  message lists those.
- Page titles: `<Section> - <Left|Right> Template (Sheet n of N)`; map: `... Template - Assembly Map`.
  Heading style in Word: Gadugi 16pt bold, underlined, colour RGB(37,99,88); note line Gadugi 10pt italic.

## How the Illustrator helper works

1. Works on the current selection (one section). Copies it (`app.copy()`), creates a NEW document
   and pastes in place (`executeMenuCommand("pasteFront")`). The original file is never changed.
2. Outline used for tiling = convex hull of all path anchors and direction handles.
   **Ignored for the outline:** text frames (labels can poke past the edge), stray single points,
   unpainted paths, hidden items and guides. Concave sections may cost an extra sheet; nothing is cut off.
3. Tiling (`planTiles`): rows across the hull, each row fitted to the shape's extent in that band,
   columns spread evenly; three row layouts are tried and the fewest sheets wins. `bestRotation`
   tries 0–179° and the user is asked before turning. Mirrored side uses the opposite angle.
4. Each sheet = the artwork clipped to the sheet (+ glue strips) on its own artboard, centred.
5. Export: one PNG per artboard (300 ppi, white), into `<chosen folder>/<Section> - Left|Right/`
   as `00-Map.png`, `Sheet-01.png`…, plus `sheets.txt` (UTF-8, tab-separated:
   first line `SIZE<TAB>w<TAB>h`, then `file<TAB>title<TAB>note`). The Word helper depends on this format.
6. Section-name default comes from the document name with `.ai/.aic`, `-LABELED`, `-Gray Filled`,
   `-Left/Right Image` stripped. 1-inch path: remembered in `Folder.userData/MakeFPPTemplates-settings.txt`,
   else looked for next to the open file, else next to the helper itself (cloud documents have no folder).

Everything between `GEO-START` and `GEO-END` is pure geometry with no Illustrator calls. Outside
Illustrator (`typeof app === "undefined"`) the script exposes it as `$GEO` and returns, which is
how `tests/geometry.test.js` runs it in Node. Keep it that way.

## ExtendScript pitfalls we actually hit (do not regress)

- ExtendScript is ES3. No `let/const`, arrow functions, template strings, `Array.prototype.forEach/map/
  filter/indexOf`, `String.prototype.trim`. ES3 *future reserved words* (`short`, `int`, `char`,
  `class`, `final`, `native`, `export`…) cannot be used as names – `function f(short)` crashed it.
  `tests/extendscript-compat.test.js` checks for these; run `npm test` before every change.
- `item.duplicate(groupInOtherDocument)` fails with Error 1200 'PARM'. Cross-document copies must go
  through the clipboard (copy, then `pasteFront` in the target doc). Within one document,
  duplicate/move into groups is fine.
- Nothing can be changed on a hidden layer ("Error 8705: Target layer cannot be modified").
  Hide layers only after all edits.
- Exporting PNGs with `saveMultipleArtboards = true` in one `exportFile` call overwrote a single file.
  Export each artboard separately: `setActiveArtboardIndex(i)` then `exportFile`.
- Illustrator turns spaces in export file names into hyphens – keep exported names space-free.
- Script errors show "Line N" – the line in the .jsx file; ask for a screenshot of the dialog.

## Fabric swatch helper (AddFabricSwatches.jsx)

- Scripting can't put art into a pattern: `doc.patterns.add()` is empty and `duplicate(pattern)` fails with
  Error 1266. What works: place + embed the picture, select it, `executeMenuCommand("Adobe Make Pattern")`,
  then `executeMenuCommand("exitFocus")` to leave pattern editing mode, find the new pattern by name diff, rename.
- Make Pattern shows a modal "new pattern has been added" notice that blocks the script; set
  `app.userInteractionLevel = DONTDISPLAYALERTS` around the loop and restore it in `finally`.
- Unknown menu command names throw `'BKey'`. Work happens on a temporary layer (her layers may be locked/hidden).
- Pure helpers (PURE-START..PURE-END) are exposed as `$FABRIC` outside Illustrator; `tests/fabric-swatches.test.js`.
- Settings: `%APPDATA%\FPP-Template-Helpers\fabric-swatches.txt` (key=value lines: folder, sizeMode, width).
- The updater's `$MenuEntries` lists every Illustrator helper and its File › Scripts launcher; add new helpers there
  and in `build-release.ps1`.

## Word helper notes

- If a working copy of the add-in is loaded (it's in Word's Startup folder) while building, Word saves the
  new add-in WITHOUT `word/_rels/vbaProject.bin.rels` and `word/vbaData.xml`, because the same macro name is
  already loaded. Word then ignores its macros (shipped broken in v1.1.0 and v1.4.1). `build-word-addin.ps1`
  therefore unloads add-ins in its hidden Word first (that session only). `scripts/check-word-addin.ps1`
  is the backstop: the build retries up to 3 times, release.ps1 checks the final zip before publishing, and the updater won't remove the
  old Normal copy while the installed add-in fails the same check. `tests/word-addin.test.js` runs these
  checks on real good/broken add-ins in `tests/fixtures/`.
- v1.5.0's updater could leave its hidden Word (`WINWORD.EXE -Embedding`) running after removing the old Normal
  copy; the next update then asked her to close a Word she couldn't see. Now `Remove-OldWordMacros` notes the PID it
  started and ends only that one if it won't quit, and the pre-install wait offers to close Word when no Word process
  has a window (`Test-OnlyHiddenWord`). `tests/updater-word.test.js`.
- A Word started by a script doesn't load Normal's macros (`NormalTemplate.VBProject` looks empty), so the
  updater opens Normal.dotm with `Documents.Open` to remove old modules.

- Shipped as a Word add-in, `FPP Template Helpers.dotm`, built from the `.bas` by
  `scripts/build-word-addin.ps1` (Word COM; needs AccessVBOM, which `-TemporarilyTrustVba` flips
  on and restores). The updater copies it into Word's Startup folder, so Word loads it on start and
  updates need no re-import. Run from View › Macros. Appends pages to the END of the active
  document; reads only `sheets.txt` + PNGs.
- Pictures are floating shapes positioned relative to the PAGE (centred, bottom 0.95 in above the
  page edge, wrap behind text) so the template's header/footer and margins don't matter.
- Don't call `Dir()` inside a `Dir()` loop – it restarts the listing. Collect names first.
- Proportion check warns if a picture's aspect ratio doesn't match the size in `sheets.txt`.
- `.bas` must keep CRLF line endings (see `.gitattributes`).

## Testing changes

1. `npm test`.
2. Real check: run the Illustrator helper on a section file (Ctrl+A first), inspect the PNGs and maps
   (Left = as drawn, Right = mirrored, labels readable, straight map outline, 1-inch box present).
3. Run the Word helper on a COPY of the pattern document; check pictures sit between header and footer.
4. Ship with `release.cmd` in the repo root (Word closed): it proposes last release + 0.1.0 and notes from
   commit subjects, asks, pushes main, tests, builds (VBA trust on only for the build) and publishes.
   `scripts/release.ps1 -DryRun` previews without publishing; `-Version`, `-Notes`, `-Yes` override. It publishes a GitHub
   release; the designer's **Update FPP Helpers** desktop icon (`src/updater/Update-FPPHelpers.ps1`,
   Windows PowerShell 5.1, ASCII only) installs the latest release. Keep the zip's file names stable:
   the updater looks for `FPP-Template-Helpers.zip` and `FPP Template Helpers.dotm`. First-time setup is the
   separate release asset `Install-FPP-Helpers.cmd` (ASCII, CRLF, name without spaces: GitHub turns spaces in
   asset names into dots); the guide links to `releases/latest/download/Install-FPP-Helpers.cmd`.
5. Output folder: `%APPDATA%\FPP-Template-Helpers\output-folder.txt` (one line, UTF-8, no BOM), shared by all
   three. Setup (`Complete-Install`) asks for it once (again only if the folder is gone) with a folder dialog
   starting at `Documents\FPP-Template-Helpers\Pattern-Sheets`, and makes the **Update Output Folder** desktop
   icon (`Update FPP Helpers.ps1 -ChooseOutputFolder`), the only way to change the saved default. The Illustrator
   dialog's "Save the sheets in" defaults to it; Browse there is for that run only (never saved). Word's
   folder picker opens there (`SavedOutputFolder`). The Word add-in's VBA project is named `FPPHelpers`.
   An old manual import in Normal.dotm shows up as a second `Normal.FPPSheets.AddTemplateSheets`.
   `Complete-Install` finds it without Word (`Module=FPPSheets|TileDocBuilder` in the PROJECT stream of
   `word/vbaProject.bin`), asks, backs Normal.dotm up to `Documents\FPP-Template-Helpers\Backups`, and removes
   only those modules via Word COM with AccessVBOM switched on just for that and restored after Word exits.
6. Self-update: the running updater is the OLD code, even after it copies the new one over itself.
   If the copied updater differs from the running one, it starts the new copy with `-Finish` (plus
   `-PreviousVersion`, `-Install`), which runs `Complete-Install` (after-install steps and closing message)
   without downloading again. Put new install steps in `Complete-Install`. Updaters older than v1.2.0 don't
   do this, so moving from those takes a second click for new steps.
7. Illustrator menu entries: the updater writes a small launcher per helper (`$MenuEntries`: `Make FPP Templates.jsx`,
   `Add Fabric Swatches.jsx`) into every
   `Program Files\Adobe\Adobe Illustrator*\Presets\<locale>\Scripts` folder. It asks first, then needs one admin prompt.
   A launcher only does `$.evalFile` on its helper in `Documents\FPP-Template-Helpers`, so updates
   need no admin rights. It is rewritten only when missing or different. Under `$.evalFile`, `$.fileName` is
   the helper's own path (checked), so the 1-inch "next to the helper" lookup still works.

## Not in this repo

The designer's section artwork, pattern documents and Word template are her work product and stay
out of version control. `tests/fixtures/dark-blue-section.json` is only extracted outline geometry.
