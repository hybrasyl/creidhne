# Changelog

All notable user-facing changes to Creidhne are recorded here. Format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versioning is
[Semantic Versioning](https://semver.org/).

<!--
Release process (the notes are authored HERE, not edited on GitHub after the fact):
  1. As you land a PR, add its user-facing change under ## [Unreleased]
     (Added / Changed / Deprecated / Removed / Fixed / Security).
  2. To cut a release: rename ## [Unreleased] to ## [X.Y.Z] - YYYY-MM-DD, add a
     fresh empty ## [Unreleased] above it, and bump package.json to X.Y.Z
     (npm version X.Y.Z --no-git-tag-version).
  3. Tag vX.Y.Z and push. The release workflow runs scripts/changelog-extract.mjs
     to pull THIS version's section into the GitHub release body, then appends the
     auto-generated PR list below it.
  4. When the release job has published the GitHub Release, start the packaged app from it, then
     run `npm run publish:version -- vX.Y.Z` (needs `gh` and a clean ../cernunnos checkout on main).
     It writes this version to the house version manifest. Running copies of Creidhne do not see
     the release until you do. The job summary reminds you.
Keep entries user-facing — internal refactors/tests show up in the appended auto list.

Write entries in ASD-STE100 Simplified Technical English (asd-ste100.org), like the rest of the
documentation in this repo:
  - One idea per sentence. Keep sentences below about 25 words.
  - Present tense, active voice. Name the actor: "Creidhne rebuilds the index", not "the index
    is rebuilt".
  - One term for one thing, through the whole file. Do not reach for a synonym for variety.
  - No idioms, no metaphor, no rhetorical asides. Give the fault, then the behaviour now.
Keep the section order of Keep a Changelog: Added, Changed, Deprecated, Removed, Fixed, Security.
One heading of each kind per version.

Entries for 1.0.0–1.7.0 predate this file and were backfilled from the published
GitHub release notes, condensed into the sections above. Those releases remain the
verbatim record; 1.0.0 shipped without notes, hence the bare stub.

Sections up to and including 1.10.0 are in the earlier, more conversational style. They are
the text that was published with those releases, so they stay as they are. 1.11.0 is the
first section written to the rules above.
-->

## [Unreleased]

### Changed

- **The AppImage file name is lower case, like the other downloads:** `creidhne-X.Y.Z.AppImage`.

## [1.16.0] - 2026-11-19

### Added

- **The item sprite picker shows the icons of your `item_icons` packs.** The Sprite and Equip Sprite fields of items and variants draw the pack icon when a pack has the id, as Brigid does, and the picker has the Vanilla and Hybrasyl choice of the other pack pickers. Hybrasyl lists every pack icon, so you can pick a modern icon (20001 and up). A pack icon takes the item colour by Brigid's rules: a modern icon is never dyed, and a pack's `dyeable` or `no_dye` list decides the others. With packs and no Dark Ages client folder, the picker lists the pack icons only. The Sprite fields accept ids up to 32767, the largest that the server can send.

### Changed

- **Creidhne runs on Electron 45.**
- **Creidhne builds with vite 8, `@vitejs/plugin-react` 6 and electron-vite 6, and tests with vitest 5 and jsdom 31.** Nothing changes in the app.
- **The world index moves to a new version.** The first time Creidhne opens a world after the update, it builds the index again. Settings → World indexes removes the old one.

### Fixed

- **Creidhne chooses between asset packs as Brigid does.** A pack with no `priority` now ranks as 100, as in Brigid, and not below every pack that has one. At one priority, the pack whose file name sorts first wins, with case ignored. Before, a picker could show the art of another pack than the one that the client shows.
- **A theme pack or an ambience pack no longer logs an unknown-type warning.** Creidhne has no field for `ui_theme` or `ambient_sounds` packs, so it skips them.
- **A formula save writes `formulas.lua` to `scripts/modules/`.** The server loads `require("formulas")` only from `scripts/modules/formulas.lua`, so a script could not load the file in `scripts/`. Remove the old `scripts/formulas.lua` from your world.
- **Creidhne no longer takes itself for a portable launch when another portable app started it.** It then cleaned the temporary folders of a portable run that it was not, and the log showed an error. Programs that Creidhne starts no longer receive the portable settings either.

### Security

- **The macOS app no longer accepts `DYLD_*` environment variables.** With them, a variable could load unsigned code into the signed app.
- **A settings save cannot give Creidhne access to a new folder or a new program.** Creidhne keeps the folders and the Taliesin program that you chose in a dialog in its own file, `grants.json`, beside the settings. The first start of this version accepts the folders and the program in your settings one time, so nothing changes for you. A whole drive is never accepted. Before Creidhne starts the Taliesin program that you chose, it checks that the file did not change. If the file changed, choose it again in Settings.
- **A junction or a symbolic link cannot lead a read or a write out of your world.** Creidhne checks the real location of each file, and refuses a file that a link puts outside the folders that you chose.
- **Open on a script runs no command shell.** A script file name that holds shell characters could run a command when you clicked Open. Creidhne now starts VS Code directly, or opens the file with the default program when it does not find VS Code.
- **Creidhne refuses an asset pack that is too large.** A damaged or hostile `.datf` file could make Creidhne use a very large amount of memory. Creidhne now refuses a pack with too many entries or too large an entry, and the log names the limit. The limits are far above the size of real packs.
- **The release build pins each tool that it runs.** Each GitHub action is pinned to one commit, the build jobs cannot change the repository, and the signing tool must match a known checksum before it gets the signing credentials.

## [1.15.0] - 2026-10-31

### Added

- **Settings → World indexes removes old world indexes.** Creidhne keeps an index of each world outside the world folder. This version starts a new version of the index, and the old one stays on disk. A world that moved also leaves its old index. Find old indexes lists each one with its size and the reason, and Remove deletes them. Creidhne does not remove an index by itself. Taliesin uses the same indexes, and builds its index again if it needs one that you removed.
- **The Species page edits species.** The page edits the key, Id, origin, player option, the three name forms, the parent species of a branch, Affinity and Resistance, the description and the bodies. Affinity and Resistance offer the elements of the active element table. A branch with an empty Affinity or Resistance shows the value that it takes from its parent. Branch Of lists only the species that can be a parent: each one that is ByBranch and is not a branch. The page lists each problem that makes the server refuse the species, including an Id or a body Id that another species uses. Player saves store the species key and the body keys, so you cannot change a key after the first save. The one exception is a copy that Duplicate makes: it has the key of the original, and the page tells you to give it a new key.
- **The Traits page edits traits.** A trait is a passive property of a character. The page edits its name, icon and icon set, category, description, exclusive group, conflicts and stat modifiers. Category and exclusive group suggest the values that other traits use. The page lists each problem that makes the server refuse the trait. When you rename a trait, Creidhne offers to update the other traits that name it in Conflicts With.
- **Element fields offer the elements of the active element table.** The active table is the one that `serverconfigs/config.xml` selects, or the only table in the world. Stat modifiers, elemental modifiers, damage elements and immunities offer its element keys. Castable Elements and spawn Offensive and Defensive Elements also offer each group as `Random:<Group>`, and `Current`, `Belt` and `Necklace`.
- **An element field shows a warning for a value to change.** It names an element that the active table does not define, and the old names `None`, `Wood`, `RandomTemuair` and `RandomExpanded`. A file that has such a value still opens and saves unchanged.
- **The element table editor reads and writes the element registry format.** A table in this format defines its elements in an Elements block. Each element has a key, an Id, a retail Id, a display name, an Ivernic name, and one element is the default. The editor also edits the Groups block, the default multiplier of the table, and the default multiplier of each row. An empty cell uses the row default, then the table default, and shows that value in grey.
- **Convert changes an old-format element table to the registry format.** It adds an Elements block, and it gives each element the Id that the element registry design gives it. It changes no multiplier.
- **The element table editor lists each problem that makes the server refuse the table.** For example, two elements with the same key or Id, no default element, a retail Id above 9, or a key such as `Current` that is reserved for a selector. A save still writes the file.
- **Reports → Duplicate keys lists the files that have the same key.** When two active files have the same key, the server loads one of them and does not tell you. The list shows each key, its type and its files, and marks keys that differ only in capitals, which the server can treat as one key or as two. **Open** goes to the file in its editor.
- **An editor names the other files that have the same key.** A notice above the editor lists them.
- **Staging keeps world files that are not ready to release.** A staged file is in `.staging/<type>/`, next to `xml/`, in the world folder. The server does not load it, the world index does not include it, and the world deploy does not copy it to a server. The **Staged** toggle in the page toolbar shows them.
- **The Staging box next to Save chooses where a save writes.** Checked, the save writes into `.staging/<type>/`; clear, into `xml/<type>/`. The folder is the same path inside the type on both sides. On a live file, check the box and save to move the file into staging. On a staged file, clear the box and save to release it with your edits. Each move keeps one file, and it does the same checks as Stage and Release. New starts with the box checked when the list shows only staged files. The box is disabled for an archived file.
- **Stage moves a live file into staging, and Release moves it back.** Both are item actions in the page toolbar. Both keep the folder that the file is in inside its type. Stage first names the live files that refer to the file, because the server cannot find a staged entity. Release refuses a file that has the name of a live file. When a released file names an entity that exists only in staging, Release offers to release that file too.
- **An editor for a staged file offers staged names.** Its pickers offer the live names and the staged names, and mark each name that exists only in staging. Its name check compares with both. An editor for a live file offers live names only.
- **A live file that names an entity that exists only in staging shows a warning.** For example, a released castable that applies a status that is still staged. The warning names each such entity.
- **Staging includes the maps that Taliesin stages.** Creidhne does not stage a map. A live nation, server config or item that names a staged-only map shows the warning. When a released file names a staged-only map, Release offers to release that map too, and the staged maps that it warps to.
- **A staged file names the live file that has its key.** Release refuses the staged file until you rename it or archive the live file.
- **Settings → Appearance → Theme gallery** shows each type of control in the theme that you use, on the page, on a card and on a dark panel. Under each control, the gallery shows its measured contrast. Use it to examine a theme. **Back** returns to Settings.
- **Two new themes: Shattered and Untamed.** Shattered is dark, with oxblood bars, a gunmetal page and a steel accent. Untamed is light, with deep forest bars, a pale green page and a leaf-green accent. Select them in Settings → Appearance.

### Changed

- **The editor pages use the house editor shell**, which Taliesin also uses. The toolbar, the context menu and the header work as before. A tooltip on an action says what it acts on, for example `Archive "Mileth Guard"` or `Archive 3 files`. A disabled action's tooltip says what to do, for example "Select a status to archive it" or "Unarchive this status before you stage it". The delete confirmation names the file.
- **A rename also updates the staged files that use the name.** The list of files to update shows them under **In staging**.
- **Save in a staged file renames the file in place.** Staging has no archive, so Save does not keep the old file.
- **Each editor page has a toolbar across the page.** It shows the page name, New, the flat or folder view, the Staged, Archived and Active toggles, and the item actions Archive, Stage, Duplicate and Delete. The title, the buttons and the tabs at the top of the file list are gone.
- **The toggles choose which files the list shows.** Active is on at the start, and at least one toggle stays on. Each set that the list shows has a header with its count. Click a header to collapse or expand its set. While you filter the list, every set is expanded.
- **The item actions follow the selection.** Archive becomes Unarchive for archived files, and Stage becomes Release for staged files. An action that does not apply to every selected file is disabled.
- **Rename is always next to Save,** and it is disabled until you change the filename or the folder. Before, it showed only after a change.
- **↺ is inside the Filename field.** The line that says what Save and Rename will do, or which filename Creidhne computes, uses the full width of the editor.
- **The notices about a file are in one area under the editor header,** with a count, and you can collapse it. The area holds the shared key notice, the staged-only reference warning, the staged twin notice, the item warnings, and the lists of problems that make the server refuse a species, a trait or an element table.
- **The nav bar has its own colour.** Before, it had the colour of the title bar, and the two bars looked like one bar. Its icons keep the colour of the title bar text.
- **The nav bar has a More button for the tools and Settings.** Formulas, Damage Calculator, Lua Helpers, Dialog Builder, Reports, Constants and Settings are in its menu. The editors stay as buttons. Before, a window at its minimum width did not show the last buttons of the bar. When the open page is in the menu, the More button has the current-page mark.
- **Castable Elements has its own line,** under Book, so its warning has the full width of the editor.
- **Castable Elements and spawn Offensive and Defensive Elements take a list.** Each selector is one chip, so a spawn with `Earth Wind Fire Water` shows four chips.
- **An empty element field means "not set".** Creidhne no longer writes `Elements="None"` into a castable that had no Elements attribute. The server then uses the default element. In the castable balancing export, such a castable shows an empty Elements cell, not `None`.
- **You enter element multipliers as multipliers, not as percentages.** Enter 0.8, not 80.
- **A new element table is in the registry format,** with Force as its default element.
- **A trait's Exclusive Group is a list of the groups that other traits name.** To make a group, pick Add group. The field says which other traits are in the group. Before, you typed the group, and the field did not show that it put the trait in the group.
- **Conflicts With adds only traits.** Typed text that is not a trait is not added. A name that the file holds and that is not a trait stays, and the problem list names it.
- **Element table groups take their members from a list of the table's elements.** Pick an element two times to make it two times as likely. Before, you typed the keys, separated by spaces.
- **The element table comment has its own line,** below the name and the default multiplier.
- **A new element takes the lowest free Id.** Add element and Convert start at 0 and skip the Ids 10 to 14, which held the old selectors. Convert gives the world table the Ids of the old element list: None is 0 and Wood is 7. Before, a new element started at 23. The editor names an Id from 10 to 14 as a problem.
- **The Danaan and Grinneal title bars are dark.** The Danaan bars are bronze and the Grinneal bars are brown. The bar text and the icons are light, with a black outline, as on Hybrasyl and Chadul.
- **The accent colour and the status colours are easy to read as text.** In every theme, the accent colour and the error, warning, info and success colours now have a contrast of 4.5:1 or more against the page, against cards and against dark panels. Chadul, Danaan, Mundanes and Dubhaimid have new accent colours. Danaan and Mundanes have darker status colours, so that they show clearly on the light page. In Chadul and Dubhaimid, filled buttons and selected chips now have dark labels.
- **The title bar is the house title bar.** It is the same in each house app. The logo is smaller, and the window buttons have the same highlight in each theme.
- **The nav bar marks the current page with the house mark.** The icon of the current page has the colour of the other icons, on a light background, with a ring around the button. The other house apps that have a nav bar use the same mark. Under the pointer, a nav icon has the same highlight as the window buttons.
- **On the Formulas page, the statuses that use a formula are filled chips.** They are in the colour of the bars, and the castables stay outlined.
- **Creidhne builds the world index again one time after this update.** The index format changed, and the old index is not used.
- **macOS: the world index is in `~/Library/Application Support/Erisco/hybindex`.** It was in `~/.config/Erisco/hybindex`. Creidhne moves the old folder the first time that it saves the index. Taliesin uses the same folder.
- **Creidhne uses the current Hybrasyl schemas.** It used the schemas of the last xml release, v0.9.7, which have no traits, no species and the old element table. The schemas now come from one xml commit that the repo names. The Constants page shows the new types. It does not show `ElementType` and `ElementList`, because the element table now defines the elements.
- **The server config in `serverconfigs/config.xml` shows the name `default`.** That is the name that the server gives it. Before, the index named it after the first `<Age>` element in the file.

### Fixed

- **Settings → Brigid Asset Packs → Use default finds Brigid's folder on macOS and Linux.** Before, it did nothing on macOS and Linux, and on Windows it named the folder `erisco`, where Brigid writes `Erisco`. It now gives `~/Library/Application Support/Erisco/Brigid/assets` on macOS and `~/.config/Erisco/Brigid/assets` on Linux.
- **A spawn group save keeps an empty Hostility.** On a spawn, an empty Hostility makes the monster neutral, and without one the monster uses its creature's hostility. A save removed the empty element, so ten world spawns would change from neutral to their creature's hostility. The Hostility section now has **Set hostility for this spawn**, and it says which of the two the spawn does.
- **A recipe save writes no empty attribute and adds no Quantity.** An ingredient with no Quantity got `Quantity="1"` on a save. A cleared Quantity wrote `Quantity=""`, which the schema does not allow, and an empty item wrote `Name=""`.
- **An element table save keeps each multiplier as the file has it.** The editor stored whole-number percentages, so a save changed 1.075 to 1.07, with no edit. A save also wrote every pair. It now writes only the pairs that the file had and the pairs that you set.
- **The damage calculator computes a formula as the server does.** Before, it accepted some formulas that the server evaluates differently or to 0:
  - `^` is bitwise XOR on the server, and `**` is the power. The calculator now shows an error for `^`, and it computes `**`.
  - `Round` needs its digits, as in `Round(x, 0)`, and it rounds half away from zero.
  - `Max` and `Min` take exactly two values. The function is `Ceiling`, not `ceil`.
  - A division by zero, or a result that is not a number, shows "the server evaluates this formula to 0".
- **The New Hybrasyl formula template writes `Max(`.** It wrote `MAX(`, which a server finds only when it matches function names in any case. Formulas that you already made from the template keep `MAX(`.
- **A castable save replaces ACQUIREDLEVEL with the level that the castable is learned at.** The server has no ACQUIREDLEVEL, so a formula saved with it evaluated to 0. The level is the Min level of the first requirement, the same level that the formula editor shows. A castable without a level requirement uses 1.
- **`scripts/formulas.lua` computes a formula as the server does.** `Round` keeps its digits, `**` is the power, `if` works, each random value is drawn one time for each call, and the original caster is a seventh parameter. A formula that uses `^` becomes a function that stops with an error that names the formula.
- **The Lua type stubs match the server again.** Set up Lua environment copies them into a world. They had lost 13 enums, among them `CreatureCondition`, `ItemFlags`, `MapFlags`, `SpawnFlags` and `LanternSize`, because the server now takes them from the Hybrasyl.Xml and DALib packages. The stubs now read each package at the version that the server uses.
- **The Lua globals list says which scripts get each global.** `caster` is only in reactor scripts. `text` is in OnHear handlers, with the new `shout` and `event`. `player_selection` is new. `invoker` and `map` are marked deprecated, because the server does not set them, and each one names what to use.
- **Linux: Launch Taliesin finds a Taliesin AppImage that is in the same folder as the Creidhne AppImage.** Creidhne looked in the temporary folder that the AppImage runs from, so it did not find Taliesin, and it asked you to select it.
- **The nav bar icons are easy to read in Danaan and Mundanes.** They used the colour of the page text, which had too little contrast against the bar. They now use the text colour of the bar in every theme.
- **Coloured chips show their colour.** In every theme, a chip with a colour looked like a plain chip. For example, **Index not built**, the **Active** library and the formula category chips looked like plain chips. Each chip now shows its colour.
- **Destructive buttons show their colour.** In Hybrasyl, Chadul, Danaan and Grinneal, every button had the theme's button colour, so **Clear**, **Delete** and **Discard** looked like any other button. They now show the error colour.
- **A disabled button looks disabled.** In Hybrasyl, Chadul, Danaan and Grinneal, a disabled icon button kept its coloured icon, and a disabled text, outlined or filled button kept the theme's accent colour. They are now grey.
- **An icon takes the colour that it is given, or the colour of the text around it.** In Hybrasyl, Chadul, Danaan and Grinneal, every icon had the theme's icon colour, so an error icon or an icon in a coloured button did not show its own colour. An unchecked checkbox is now grey, like an unselected radio button, and is easier to see.
- **The close button on the title bar turns red under the pointer.** In Hybrasyl, Chadul, Danaan and Grinneal, it showed a yellow skull on cyan, which was almost not visible.
- **The update notice shows its link, its close button and its icon in the colour of its text.** Before, the **View release** link and the close button used the accent colour on the accent fill. Labels on filled chips and filled alerts now have enough contrast against their fill.
- **Mundanes: a link is easy to read after you open it.** A visited link had too little contrast against the page. In every theme, a link now has a contrast of 4.5:1 or more at rest, under the pointer and after you open it.
- **On the Dashboard, the counts that open a page are easy to read.** They used a light shade of the accent colour, which had too little contrast on the light pages of Danaan and Mundanes. They now use the accent colour.
- **The selected theme in Settings has a clear mark in every theme.** The border and the check mark used a light shade of the accent colour, which was near the page colour in Danaan.
- **The default NPC species list names one member of each species.** It had three plural names: Aliarim, Nitharim and Sylarim. They are now Aliari, Nithari and Sylshari. Sylarim is now Sylsharim in the lore. This list fills a world's NPC species only when its `constants.json` has none, so a world list that you already have does not change.

### Security

- **Creidhne runs on Electron 44.10.0.** This release bundles Node 24.22.1 and Chromium 152.0.7977.169, with their security fixes. It also stops trust in the compromised eMudhra intermediate certificates. Creidhne connects to the network only through Chromium, so the Brotli fault in Node (CVE-2026-111497) did not apply to it.

## [1.14.0] - 2026-10-10

### Added

- **Settings has a Check for updates button.** It is on the About card, next to the version. It tells you that Creidhne is up to date, that a newer version is available (with a link to the release), or why it could not check. On macOS, Creidhne → Check for Updates… goes to it.
- **Creidhne has macOS window controls and a macOS menu.** On macOS the title bar shows the native close, minimize and zoom buttons at the left, and no logo or name. The menu bar has Creidhne's own commands: Settings (⌘,), Save (⌘S), Launch Taliesin, the reference panel, and every page in a Go menu (⌘1 to ⌘9 for the first nine). Electron's default menu, which had a Reload item that discarded unsaved edits, is gone. Windows and Linux do not change.

### Changed

- **Creidhne reads its version list from the house version manifest.** The update notice read GitHub's releases API before. Now Creidhne reads one public file that lists the latest version of every house app. The notice still appears once, 10 seconds after start, and closing it still hides that version until a newer one is released.
- **Creidhne runs on Electron 44.** Electron 41 gets no more security fixes.
- **File and folder pickers open in the last folder you picked.** Electron 44 opens a picker in Downloads when the app gives it no folder. Each picker now opens in its own folder when it has one (for example, the world for Import Formula Library), then in the last folder you picked, then in the active world, then in Documents.

### Removed

- **The channel that wrote any text to any world file is gone.** Nothing in Creidhne used it. Every world file is now written by the save for its type, which serializes the data first.
- **The formula budget modifier does not offer Stepped Tiers.** The mode had no settings and no effect: a formula set to it used its coefficients unchanged, as with None, and nothing said so. It returns when it is built. A saved Stepped Tiers setting opens as None, which is how it computed.

### Fixed

- **The portable exe no longer flashes a blank window when Creidhne closes.** The portable exe showed a splash image while it unpacked Creidhne. That image made it show its own blank Setup window again for a moment after Creidhne closed. The image is gone. While the portable exe unpacks, you now see a busy cursor and no image, until the Creidhne splash appears.
- **Creidhne closes when it is not the active window.** A close from the taskbar while another window had focus did nothing, and a quit did not finish.
- **⌘Q quits Creidhne on macOS.** The unsaved-changes check stopped the quit, and Creidhne stayed open with no window.
- **⌘-click selects files on macOS.** Control-click is a right-click on macOS, so the file list now uses ⌘-click to add a file to the selection, as Finder does.
- **The Linux icon matches the macOS icon.** The .deb and the AppImage installed the Windows star icon. They now install the navy-and-gold tile, as macOS does. On Linux, the window also uses the tile, so the taskbar shows the same icon as the launcher.
- **The portable exe removes the folders that earlier launches left in `%TEMP%`.** The portable exe unpacks Creidhne into a new `%TEMP%\ns*.tmp` folder at each launch, and deletes that folder when Creidhne closes. If the portable exe process was stopped before Creidhne closed, the folder stayed, and no later launch removed it. Each folder holds a full copy of Creidhne. Now, 30 seconds after a portable launch, Creidhne deletes these folders. It deletes only a folder that holds a copy of Creidhne, that is older than ten minutes, and that no running copy uses.
- **Dialog export makes Lua that parses for every sequence name.** A text key is the sequence name without the prefix that the sequences share. That key could become a Lua keyword (`farewell_end` gave `end`) or start with a digit (`quest_1` gave `1`), and the exported script did not parse, so the server disabled the NPC's script. Such a key now starts with `s_`, for example `s_end`. The validator also refuses a dialog name that is a Lua keyword, or one of the names the server gives every script (`world`, `logger`, `utility`, `this_script`).
- **A loot set keeps all its tables when you save it.** A loot set can hold more than one table, and a table more than one Items list. The loot editor showed only the first of each, and a save deleted the others. For example, each Mileth Crypt loot set in ceridwen gives each item its own table, so a save kept one item of twenty. The editor now shows every table and every Items list, and has Add Table and Add Items List buttons. A creature's or a spawn group's loot can also hold loot tables, gold and XP directly, not through a loot set. A save deleted those too. The editor still shows only the loot sets, but a save now keeps the rest unchanged, and a notice tells you that it is there.
- **A `$` in a comment, a location or a formula value is saved as written.** Creidhne changed `$&`, `$'`, `` $` ``, `$1` and `$$` in a designer comment, an NPC location or a creidhne:meta value when it saved the file. For example, `a $& b` became `a <Name>Bob</Name> b`. In a formula template field, `$&` froze the formula editor. Each of these now keeps the value as you typed it.

### Security

- **Creidhne refuses to start from a changed app archive.** On Windows and macOS, Creidhne checks its app archive against a hash that the build puts in the executable. If the archive changed after the build, Creidhne does not start.

## [1.13.1] - 2026-09-20

### Changed

- **Deleting a dialog is a clear step.** The Dialog Builder shows a Delete button for an open
  dialog and a delete icon on each entry in the list, and asks you to confirm before it removes
  the file. A new dialog you have not saved has a Discard button instead. Lua you have already
  pasted into a script is not affected by either.

### Fixed

- **Dependencies are current.** Creidhne updates its packages within their declared ranges,
  which clears the eight reported vulnerabilities in transitive packages. The application code
  is unchanged.
- **The message after a delete is shown.** When you deleted the open dialog, the confirmation
  message was lost with the editor. It now shows above the page.

## [1.13.0] - 2026-09-20

### Added

- **A Dialog Builder page.** Compose an NPC dialog in a form: sequences, text, options, jumps,
  function calls, text input, pursuits and global sequences. Creidhne saves the dialog as JSON in
  the world under `.creidhne/dialogs/`, so you can reopen and edit it. Export renders the Lua for
  you to paste into the NPC script. Creidhne refuses to export while the dialog has a fault a
  player would find in game: a jump to a sequence that does not exist, a sequence name used
  twice, an option with nowhere to go, an options dialog with no options. Creidhne writes nothing
  under `scripts/`. The exported text is keyed by sequence, the way the trainer scripts are
  written by hand, so `on_honey.menu` is the menu text. A second export mode renders the dialog
  as a Lua module for `scripts/modules/dialogs/`, where each NPC that installs it can supply its
  own words for any key, so several NPCs share one dialog with their own voice. The Scripts tile
  on the dashboard opens the page.

### Changed

- **The toolbar icons match Taliesin.** The page icons carried the same heavy black outline and
  drop shadow as the window controls. They now use the soft outline and no shadow that Taliesin
  uses for its page icons. The window controls keep their outline and shadow, which match
  Taliesin's title bar.
- **Server Config picks names from the world.** Death Map and each New Player Start Map offer
  the map names in the world index. Coma offers the status names; its label is now Coma Status,
  because the server reads the value as a status name. World Data Directory has a folder button
  that opens the system folder dialog. Each field still accepts a typed value.

### Fixed

- **The window no longer flashes white when you close Creidhne.** The window has no fixed
  background colour, because two of the six themes are light, so the system painted its default
  white for the last frame before the window left the screen. Creidhne now hides the window before
  it closes. This applies to the close button, Alt+F4 and quit.
- **Creidhne closes when its editor process has stopped.** The close button asked the editor
  whether there was unsaved work and waited for the answer. If the editor process had crashed or
  stopped responding, the answer never came and the window could not be closed. Creidhne now
  skips the question in that case, the same as Taliesin.

## [1.12.0] - 2026-08-29

### Added

- **An NPC has a Species field.** It sits between Job and Location in the NPC editor. Pick a
  species from the list or type a new one, and Creidhne adds it to the list. The list starts with
  the 27 species from the lore notes, and you can edit it on the Constants page under NPC Species.
  Creidhne records the species the way it records the job, in the `creidhne:meta` annotation, so
  the server sees no change.

### Fixed

- **A rename now repairs five more kinds of reference.** When you change a `<Name>`, Creidhne
  offers to update the files that use the old name. A new survey of the production world found
  five places the offer did not cover: maps that place an NPC (318 references), items that
  require a castable or modify one cast (71), items that add or remove a status on use (3),
  recipes that name an item as output or ingredient, and variants that require a castable. The
  NPC editor now makes the offer, and the other places repair with the offer their editors
  already make.
- **Creidhne finds Taliesin when it is a downloaded release file.** Creidhne looked for a file named
  exactly `taliesin.exe`, which is the name only an installed copy has. A release file carries its
  version, for example `taliesin-2.11.0-portable.exe`, so a copy next to Creidhne was not found.
  Creidhne now accepts the release names. It does not accept the installer, `-setup.exe`, because
  that file starts an installation and does not start Taliesin.
- **A Taliesin path you select by hand takes effect immediately.** Creidhne asked the main process
  where Taliesin is before it wrote your selection to disk, so the answer was about the previous
  value. The Launch button stayed off until you left the page and came back.

## [1.11.0] - 2026-08-11

### Added

- **You can rename a file and keep one file.** Change the filename, then click Rename. Creidhne
  changes the name of the file. It makes no second file, and it archives nothing.

  Save keeps its behaviour. A Save with a new filename writes a new file and archives the old one.
  Use Save when you replace an entity and want to keep the old one as a record. Use Rename when
  you only want a different filename. The text below the Filename field tells you what each button
  does.

  Rename also writes your other changes to the file. The Rename button shows only when the
  filename or the folder is different.

  A filename is not the entity name. The server finds an entity by its `<Name>`, so a new filename
  breaks nothing and needs no correction to other files.

- **The file list can open and close all folders together.** Use the new button beside the folder
  view button. The button is off while you filter, because a filter opens every folder that has a
  result.

- **The filter box has a clear button.** Click the X to empty the filter. The X shows only when
  the filter has text.

- **Creidhne offers to correct the other files when you change a name.** A name is a key. The
  server finds an entity by its name, so a changed name breaks every file that uses the old one.
  The file you edited is correct. The broken files are somewhere else, and Creidhne gave you no
  message.

  Creidhne now looks for the files that use the old name before it writes anything. It tells you
  how many references it found, and in which files. You then choose one of three actions:
  - **Update** — Creidhne saves the entity and corrects every file in the list.
  - **Skip** — Creidhne saves the entity. The other files keep the old name.
  - **Cancel** — Creidhne writes nothing.

  The offer applies to items, castables, creatures, behavior sets, loot sets, spawn groups,
  statuses, variant groups and nations. Creidhne makes the offer when you change the `<Name>`,
  whether or not you also change the file name.

  Creidhne corrects only the name inside each reference, so each file gets a one-line change.
  It also corrects the spawn groups that map files use, which Creidhne has no editor for.
  Creidhne does not change archived files in `.ignore`.

  If two entities already have the old name, Creidhne cannot tell which one the other files
  mean. It then saves your change, makes no offer, and tells you the reason.

- **The Exports page is now Reports, and you can build your own report.** Choose the
  castable fields, set their order, filter the rows, and pick CSV or JSON. Creidhne shows
  how many castables match while you work.

  The three earlier exports are built-in reports with the same output as before. Balancing
  CSV, Web CSV and Web JSON are read-only, because the balancing workbook and the Hybrasyl
  website read their columns. Use Clone to make a copy that you can edit.

  Creidhne saves your reports to `.creidhne/reports.json` in the world folder. A report goes
  with the world, so you can share it through the world repository. Creidhne loads the
  reports that are valid and tells you about each one it cannot read.

  A filter takes eleven fields: class, book, type, is test, is GM, deprecated, is assail, has
  a trainer, category, level and name. Match all of the rules or any one of them.

- **Reports work for items as well as castables.** Choose what to report on at the top of the
  Reports page. Creidhne changes the fields, the filters and the built-in reports together.

  Items ship one built-in report, Items CSV. It carries the name, slot, value, damage,
  requirement and bonus-stat columns. Clone it to change the columns.

  An item report can also show which merchants sell an item, and which loot sets contain it.
  Creidhne reads both from the world index.

  An item filter takes eleven fields: name, slot, weapon type, is equipment, is a weapon, has a
  vendor, in a loot set, shop tab, category, value and level required.

### Changed

- **Creidhne has a Windows installer.** Before this change Windows got a portable program file
  only. The installer puts Creidhne in your Start Menu, makes a desktop shortcut, and adds an
  entry to Add or Remove Programs. It installs for your user account, so it asks for no
  administrator permission. You choose the folder.

  The portable program file continues. Use it if you want no installation. Each release now
  gives you five downloads: the Windows installer, the Windows portable file, a Linux `.deb`,
  a Linux AppImage, and a macOS disk image. Creidhne signs both Windows files.

- **Creidhne runs as a single instance.** A second launch brings the window you already
  have to the front. Creidhne restores that window first if it is minimized. Two copies
  shared one settings file, one world index and one session log. Each copy wrote over the
  other's changes.

- **Creidhne uses lowercase filenames for its downloads.** The portable download is now
  `creidhne-1.10.0-portable.exe`, not `Creidhne-1.10.0-portable.exe`. The Windows program
  file is now `creidhne.exe`. Every other Hybrasyl tool uses lowercase. The application
  name is unchanged. Make a new desktop shortcut if you have one to the old filename.

- **Creidhne finds Taliesin without configuration.** Creidhne looks next to itself first.
  It then looks for the installed application. The Launch Taliesin button in the toolbar
  works immediately, and so do the Maps and World Maps cards on the Dashboard. Before this
  change all three stayed disabled until you set a path in Settings.

  The path in Settings is now an override for an unusual install. A path you already set
  continues to work.

  Settings shows where Creidhne found Taliesin. Settings also warns you when a path you
  set no longer exists. Before this change Creidhne used a different path and told you
  nothing. A failed launch now gives the reason.

  Creidhne starts the companion application on macOS and Linux. The file picker accepts a
  `.app` bundle, an AppImage or a desktop entry. Before this change it accepted only
  `.exe` files. Creidhne starts each type the way its platform requires. On macOS Creidhne
  activates a Taliesin window that is already open.

- **Creidhne turns off hardware acceleration in a remote session.** A remote session has
  no GPU. Chromium then draws in software but still pays for GPU compositing. Remote
  Desktop encodes every repaint again after that. Creidhne has no window frame, so a
  window drag takes the most expensive path. Creidhne also removes the panel blur that
  four of the six themes use. A blur makes Chromium read and blur the area behind each
  panel on every frame of a drag.

  Creidhne can miss a reconnected session. Windows writes the session name at logon and
  does not revise it. Windows reconnects your session if you connect to a machine that
  already has it open at the console. Every program then reports a local session. Set
  `CREIDHNE_DISABLE_GPU=1` before you start Creidhne to force software rendering. Set
  `CREIDHNE_DISABLE_GPU=0` to force hardware acceleration on. The README gives the detail.

- **Creidhne rebuilds the world index once, when you first open a library.** The index
  format changed, so Creidhne discards the old cache. The progress pill shows the rebuild.
  Creidhne changes no file in the world folder.

### Fixed

- **A change of capital letters in a filename no longer removes the entity.** Windows and macOS
  read `Bash.xml` and `bash.xml` as one file. Creidhne wrote the new name over the same file, then
  archived it. The entity then had no active file, and the server did not load it. Creidhne showed
  a message that the save was correct. Creidhne now sees that the two names are one file and
  changes the name. Linux was not affected.

- **The circle on the startup screen is round again.** The startup screen put its contents in
  one vertical column. The column was taller than the window on some screens. The circle was
  the only item that could get smaller, so it took all of the difference and showed as an
  oval. The amount changed with the screen scale and with the font, so the shape was different
  on Windows and on Linux. Creidhne now holds every item at its own size. The logo is also a
  little smaller, so the column fits.

- **Creidhne refuses a bad save instead of writing a broken world file.** Six of the fourteen
  entity types wrote a file for any value that reached the save handler. A castable written
  this way had an empty name. The file loads, and the server then keys it against nothing.
  Creidhne now checks each save before it writes. A refused save gives the reason and changes
  no file. Creidhne also records the reason in `ipc-validation.log`, beside your settings.

- **The duplicate-name warning sees a server config that you saved in the same session.**
  The Server Configs page did not rebuild the world index after a save. The name of a new
  server config stayed out of the index until the next index build. The duplicate-name
  warning reads the index, so it reported a free name for a name that you had already used.
  Two files with one name make one of them unreachable on the server. Every other editor
  page rebuilt its index section after a save. The Server Configs page now does the same.

- **The duplicate-name warning uses the same name rule as the server.** Each editor compared
  names in lowercase. The server compares names in lowercase and in one Unicode form. Two
  names that differ only in Unicode form are one name to the server. The editor read them as
  two names and reported no duplicate. All editors now use the rule that the world index
  uses. The names in the production world are unaffected, because they use plain ASCII.

- **Creidhne keeps the NPC Location note when you save.** The NPC editor did not read the
  `<!-- Location: -->` line. 572 of the 594 NPCs in the production world carry that line.
  The field showed as empty, and a save deleted the line. Creidhne now loads the Location,
  shows it, and writes it back on the line after the name.

- **Creidhne keeps NPC pricing when you save.** Bank and Repair lost their Nation and
  Discount values. Post lost every Surcharge. The editor had no field for them. Across the
  production world a save deleted 31 Nation values and 6 Surcharges. A save now deletes
  none of them.

- **Selected controls are visible on the hybrasyl theme.** The theme's primary colour was
  the same value as the page background. A control that shows an active or selected state
  used the page colour. Unselected controls kept their grey, so the display was reversed.
  This affected the selected chip, the highlighted border in the sprite, icon, sound,
  effect and portrait pickers, and the monospace text on the Lua Helpers page. Primary is
  now the blue that the palette already held. Label text is dark, so button and chip
  captions meet the contrast requirement.

- **Creidhne no longer escapes an `&` twice.** The world index reported a name like
  `The Crow & Cask` as `The Crow &amp; Cask`. Creidhne wrote `&amp;amp;` when you picked
  that name from a list and saved. No map matches that value, so the warp to it stopped
  working. The production world holds two such warps. Pick the destination again to repair
  each one.

- **The weapon pickers show every weapon.** The world index dropped a weapon that leaves
  the large-damage range at its default. It also dropped a weapon that writes `<Damage>`
  as a paired tag instead of a self-closing tag. The index reported no error. Oak Stick is
  the weapon this affected.

- **The portable build does not show "Creidhne cannot be closed."** A second copy of the
  portable exe unpacked over the copy that was already running. The launcher failed for
  about five seconds and then showed a Retry/Cancel box. This was most common over Remote
  Desktop, which is slower. Each launch now unpacks to its own directory. The second copy
  brings the first window to the front.

- **Creidhne finds the Dark Ages client on Linux and macOS.** The client installer writes
  `Legend.dat` with a capital L, and Creidhne asked for `legend.dat`. Windows ignores the
  difference, but Linux and macOS do not. A correct install showed a red or yellow
  client-path indicator. Every sprite, icon, sound and portrait picker was empty. Creidhne
  now asks the folder for the real spelling. Any mix of upper and lower case works.

- **You can close the update banner, and a stray click does not silence it.** The banner
  had no close button. MUI draws its own close button only when the banner carries no
  other button, and the View release button counted. The only way to remove the banner was
  a click elsewhere in the window. That click recorded the version as dismissed, so the
  banner did not return for that release. The banner now carries a close button. Only that
  button records the dismissal.

- **Creidhne generates every icon size, and a Linux install gets a full icon set.** The
  application icon was one 256-pixel image made by hand. Its edges were hard steps instead
  of a smooth outline, and it was one pixel short of its canvas. Creidhne now generates
  every size from the 1024-pixel master. A Linux install receives every size it expects
  instead of one. Creidhne also associates its window with its desktop entry. The taskbar
  and the application switcher now show the Creidhne icon.

- **The spawn group editor keeps your work after the first save.** You created a spawn
  group, filled it in, and saved. The editor then reset itself to an empty spawn group.
  The file on disk was correct, but the editor discarded what you had typed. The editor
  now shows the spawn group you saved. Every other editor already did this.

- **The formula list shows the category chip.** Each formula carries the coloured category
  chip that the formula picker shows. The chip was lost when the formula list moved to the
  shared file list. A category was visible only after you opened the formula.

- **The spawn group and localization editors warn you before a save writes a new file.**
  You changed the filename or the folder, and the editor said nothing. The save then wrote
  a new file and moved the old file to the archive. Both editors now mark the Filename
  field and name the destination, as the other twelve editors do. Each editor also disables
  the regenerate button when the filename already matches the computed name.

### Security

- **Creidhne applies its content rules to each window, and to the startup window as well.**
  Before this change Creidhne declared the rules inside the page. A page applies such a rule
  only after it reads the declaration, so anything before that point had no rule. The startup
  window had no rule at all. Creidhne now sends the rules with each page, before the page
  starts. The startup window gets a stricter set, because it uses no scripts.

  Creidhne also no longer permits an image from the network. The editor shows one image of its
  own, and it draws each sprite from data that the world folder supplies. No part of the
  interface needs an image from the network.

- **Creidhne checks its release builds for the Electron protections.** One protection stops a
  person from starting the Creidhne program as a general script tool. The build applies these
  protections, but nothing confirmed the result. A build that stops applying them gives no
  error and looks correct. Creidhne now reads each release build and stops the release if a
  protection is absent.

- **Creidhne uses Electron 41.10.4.** This version closes five advisories. Two of them are
  a context-isolation bypass and a `contextBridge` prototype-setter leak. Creidhne runs
  its renderer in a sandbox, and both advisories reach a sandboxed application.

- **Creidhne clears the remaining dependency advisories.** `npm audit` now reports
  nothing. Every advisory was in build and lint tooling, not in code that Creidhne ships.

## [1.10.0] - 2026-08-01

### Added

- **Spellbooks** are now a top-level editor. A spellbook is a named bundle of
  castable categories and/or individual castables, with a live preview of the
  full spell list it resolves to (categories expanded to their members). Saving a
  book stamps its name as a category onto every castable it covers, so a behavior
  set can pull in the whole book with one token — the Castables section of the
  behavior-set editor has a new **Add from spellbook** picker for that. A
  confirmation appears first when a book would edit many castable files. This
  replaces the old Spell Books tab in Constants; existing books carry over.

- Every entity editor now has a **Folder** picker next to the filename, so you can
  file a new entity into a subfolder (`castables/universal/…`) or move an existing
  one between folders. Type a folder that doesn't exist yet and it's created on
  save. Previously subfolders could only be read: anything you created landed at
  the type root, and moving a file meant doing it outside the app.

- **What's new** — Settings has a new button that shows the release notes in the
  app. It replaces "Reveal logs folder", which stays available from the "Report an
  issue" dialog.

- **Castables can be exported as JSON** for the Hybrasyl website, alongside the
  existing CSV. It carries the same data as the web CSV and excludes test and GM
  abilities in the same way.

- **macOS builds have a proper app icon** — a gold dividers mark on a dark
  squircle, drawn for the Dock and sized to Apple's icon grid instead of the
  square logo the other platforms use. Windows and Linux are unchanged.

### Changed

- **The two castable exports are now one Castables card with three buttons** —
  Balancing CSV, Web CSV and Web JSON — and all three are built from one shared
  record, so their columns can no longer drift apart. The balancing export saves
  as `castables_balancing.csv` rather than `castables_excel.csv`, and only the
  button you press shows a spinner.

- **A castable with no requirements now exports its minimum stats rather than
  blanks.** 3 is the minimum stat and 1 the minimum level, so the balancing
  export reads the same as the website already did. Two further column fixes:
  requirement stats are ordered Str, Int, Wis, Con, Dex everywhere (the web CSV
  had Dex and Con reversed), and the balancing sheet's status columns are all
  named `StatusAdd1`/`StatusAdd2`/`StatusAdd3` — previously only the first was.

- **The download is smaller and the boot reads as one piece.** The portable build
  dropped from about 105 MB to about 87 MB — Creidhne no longer ships its
  interface libraries, test files or documentation inside the app, and the logo
  art is now sized for where it is drawn instead of decoded from a 1024px master
  every time. The portable extraction screen is also a frozen frame of the app
  splash, so the two screens you see at startup now match.

- The **Lua Helpers page** is now a grid of cards matching Settings, and scrolls
  properly — the setup tips previously ran off the bottom of the window on larger
  displays with no way to reach them.

- Links in the **hybrasyl** theme now use the info accent, so they read clearly
  instead of blending into the low-contrast primary blue.

### Fixed

- Renaming a **spawn group** now actually takes effect. The filename field was
  being ignored on save — the file was always written back under its original
  name — and now behaves like every other editor, archiving the file it replaces.

- **The custom scrollbar now follows the theme.** It was hardcoded to the
  hybrasyl teal on a dark gutter, so it looked wrong under the other themes —
  especially the light corporate one. It now recolors from the active theme's
  palette.

- **Sprites and portraits now render true to the client.** Creidhne moved to
  dalib 3.0, which fixes the SPF decode (NPC portraits and other SPF frames now
  honor each frame's offset and pitch, so frames no longer skew or shift) and draws
  ground tiles like the game does. Some art that looked wrong or misaligned in the
  pickers now matches what players see.

- **Lua IntelliSense is quiet out of the box.** The bundled type stubs no longer
  report problems of their own (they describe a C# API, so Lua lint rules don't
  apply to them), and the generated `.luarc.json` now also silences
  `undefined-global` and accepts Hybrasyl's `!=` inequality operator instead of
  flagging it as a syntax error. The Helpers page documents the equivalent manual
  VS Code settings for anyone whose workspace root isn't `world/scripts/`.

### Security

- **Creidhne's interface now runs in a sandbox, and the boundary around it is
  closed.** The window that draws the editor no longer has direct access to the
  operating system; it reaches the file system only through the small, named set
  of operations Creidhne exposes to it. Each of those requests is now checked to
  come from a real Creidhne window before it runs. Links open in your browser
  only when they are ordinary web or mail links, the window can no longer be
  navigated away from the app itself, and the packaged build closes a known way
  of restarting Electron as a general-purpose script runner. Nothing you do in
  the app changes; this closes routes a malicious world file or link could
  otherwise have taken.

- Cleared a high-severity denial-of-service advisory in `brace-expansion`
  (GHSA-mh99-v99m-4gvg) that reached the project through build tooling only. No
  shipped code was affected, and the app itself is unchanged.

## [1.9.0] - 2026-07-19

### Added

- **Report an issue.** A new bug icon in the toolbar (and a button on the Settings
  About card) opens a report dialog: describe what happened and either open a
  prefilled GitHub issue or copy the report to your clipboard. Creidhne now keeps
  the last five session logs (errors only) under a **logs** folder you can reveal
  from the dialog. Attached diagnostics — app version, OS, and recent errors — are
  automatically scrubbed of usernames, file paths, and other identifying details,
  and shown to you for review before anything is sent.

### Changed

- The **Settings page** is now a grid of cards, each framing a section
  (Appearance, Content Libraries, Dark Ages Client, Brigid Assets, Companion App,
  About) instead of one long scrolling list.
- The theme selector is now a **visual picker**: each theme is a preview card
  painted in its own palette, replacing the plain dropdown.
- **About** moved from the title bar into a Settings **About** card, now modelled
  on the sibling apps: app logo, name, version line, project links, and a **Reveal
  settings folder** button alongside the About dialog.
- The title-bar wordmark and toolbar icons now carry a black keyline outline and a
  soft drop-shadow on the stylized themes, lifting them off the chrome. The
  corporate themes (Mundanes, Dubhaimid) stay flat.

### Fixed

- **Install Lua types** now works in installed builds. The bundled Lua type stubs
  were missing from packaged releases, so the Helpers action failed with a
  "cannot find lua-stubs" error; they now ship with the app. This also restores the
  XSD-derived value lists in the Constants editor, which were empty in packaged
  builds for the same reason.

## [1.8.0] - 2026-07-16

### Added

- Editor file lists now show **Active** and **Archived** as tabs, replacing the
  show/hide-archived eye toggle. The archived list is virtualized too, so large
  archives (Spawngroups has 583) scroll smoothly.
- File lists can **group by folder** or show one flat list, toggled from the
  panel header. The choice is saved and applies to every editor.
- Two new corporate themes — **Mundanes** (light) and **Dubhaimid** (dark) —
  bringing the theme count to six. Both use flat window-control chrome rather
  than the sculpted Hybrasyl-style buttons.

### Changed

- The world index cache format advanced a version. The cache is stored per
  format version, so **the first launch after updating rebuilds the index once
  for each world** — that's expected and needs no action.
- Upgraded to **React 19** and replaced the unmaintained Recoil state layer with
  Zustand. No change to how the app behaves; Recoil couldn't run on React 19 and
  was holding the app back on React 18.

### Fixed

- Castables filed in a subdirectory were **missing from both CSV exports** and
  from the Constants category/vendor-tab/job/family scans. Every place that
  reads world XML now searches subdirectories, and still ignores `.ignore/`.
- Renaming a file filed in a subdirectory silently moved it to the top level of
  its type. It now stays where it was filed.
- Archiving a file from a subdirectory flattened it into the top of `.ignore/`,
  and unarchiving returned it to the top level rather than where it came from.
  Two same-named files in different folders could also collide, silently
  renaming one to `name_1.xml`. Archive now mirrors the folder structure and
  round-trips.
- A reference could resolve to an archived entity when a live one shared its
  name, showing content the server never loads.
- The file list lost its selection highlight after renaming a file.
- About dialog links now use the theme's info color so they're readable on the
  Hybrasyl theme (they previously used the near-black primary color).
- Recognize the new `town_maps` asset-pack content type (a Brigid runtime/UI type
  Creidhne doesn't consume) so loading such a pack is silently skipped instead of
  logging an "unknown content_type" warning.
- Creidhne identified itself to Windows under a boilerplate app id, so it could
  show up wrong in the taskbar and Task Manager and misbehave when pinned.

## [1.7.0] - 2026-07-02

### Added

- **Hybrid formula generator** — "New Hybrid" on the Formulas page creates a linked pair of
  complementary formulas in one step: a direct-hit formula (for a castable) and an over-time
  formula (for a status), split by a direct/over-time percentage that scales each half's
  coefficient. The two stay linked — editing the split re-derives the partner, and
  archiving/deleting one applies to both.
- **Hybrid over-time delivery (HyoT)** — formula delivery now exposes the full model:
  effect-aware DoT/HoT for pure over-time plus HyoT for the hybrid over-time portion, with a
  per-formula split. (The `HDOT` coefficient key was renamed to `HYOT`, auto-migrated on load.)
- **Startup splash screen** — a branded splash appears instantly at launch and the main window
  is held back until the UI has hydrated, so the first frame you see is already populated.

### Fixed

- Heal-over-time formulas were silently assembling with a coefficient of 0 (the editor built
  `HEAL_ST_DOT`, but the catalog key is `HEAL_ST_HOT`) — now resolves correctly.
- Settings page is fixed to the window height with an internal scrollbar.
- Pickers rescan for newly-added `.datf` asset packs each time they open (no restart needed).
- Resolved React console warnings (key-in-spread, DOM `alignItems`).

### Changed

- **~48% smaller startup bundle** — initial JS dropped 2.77 MB → 1.43 MB via route
  code-splitting, and the 4.9 MB SVG logo was replaced with the branded PNG.
- Snappier pickers & editors — resolved pack images are cached in the renderer (far fewer IPC
  round-trips per grid scroll); the file-list panel, sprite canvases, Damage Calculator, and
  Spawngroup editor no longer re-filter/re-allocate/re-render on unrelated changes.
- Less main-process I/O — opening a picker no longer re-unzips every `.datf` when nothing
  changed, and reference lookups resolve via the index instead of parsing a whole directory.

## [1.6.0] - 2026-06-29

### Changed

- **World index moved out of your git repo.** The derived index used to be written into
  `world/.creidhne/` (polluting the world repo); it now lives in a per-machine shared cache —
  `%LOCALAPPDATA%\Erisco\hybindex\` (Windows) / `~/.config/erisco/hybindex/` (macOS/Linux).
  Authoritative `constants.json` / `formulas.json` stay in `world/.creidhne/`. The cache is
  shared with Taliesin, so both tools build it once; multiple libraries get separate caches.
  Creidhne cleans up the old in-repo index files automatically on the next build.
- **Faster, incremental index builds** — each XML file is read once, reads run in parallel, and
  rebuilds skip unchanged sections via a build signature (a no-change rebuild is near-instant).
- **Settings moved to LocalAppData** — settings now live in `%LOCALAPPDATA%\Erisco\Creidhne`
  (Local) instead of Roaming, migrated automatically on first launch.

### Added

- **Self-healing index on load** — opening a library whose index is missing (fresh clone) or
  stale (edited outside Creidhne) rebuilds it automatically; no manual "Rebuild Index" needed.

## [1.5.2] - 2026-06-24

### Added

- Creature sprites render from `hades.dat` at runtime.

### Changed

- Signed + notarized universal macOS dmg builds in the release pipeline.
- Resolved 9 of 10 npm audit advisories.

## [1.5.1] - 2026-06-19

### Changed

- Windows build signing added; Ubuntu `.deb` / AppImage artifacts added to releases.

## [1.5.0] - 2026-04-26

### Added

- **Bulk operations across every editor** — multiselect with Ctrl/Shift, then archive,
  unarchive, delete, or duplicate any number of files at once. Delete moves to the OS Recycle
  Bin / Trash with a confirmation; right-click mirrors the toolbar.
- **Formula archive + Formulas page redesign** — formulas archive in place and the Formulas page
  uses the same shared list panel as every other editor. Castables/statuses referencing an
  archived formula highlight red with a "Replace before saving" prompt; the formula picker hides
  archived entries by default (toggle to show).
- Creature `WeaponPicker` reading from the indexed item set, with subtype-level weapon
  persistence; Castable Reactor `Uses` accepts formulas; a proper Variants section.

### Fixed

- Stuck index-build progress pill after partial rebuilds.
- Dashboard / ManageLibraries rebuild buttons no longer wipe constants-derived index fields.
- `formulasSchema` was silently stripping `description` / `category` / `patternId` on save (zod 4
  strips by default) — now passes them through.

### Security

- Path-safety guards (`assertInsideAnyRoot`) on every IPC handler — the renderer cannot reach
  paths outside the configured library / clientPath / dialog-blessed roots.
- `app:launchCompanion` whitelisted to `settings.taliesinPath`.
- zod schemas validate `settings:save`, `constants:saveUserConstants`, `constants:addValue`,
  `formulas:save`; failures land a breadcrumb in `ipc-validation.log`.

## [1.4.0] - 2026-04-19

### Added

- **Launch Taliesin from Creidhne** — the companion app opens directly, no more hunting for the
  other window (mirroring the "Launch Creidhne" button Taliesin has shipped since v2.0.0). An
  anvil toolbar button launches it from anywhere; the Maps and World Maps dashboard cards are no
  longer disabled and open it too. Configure the path under _Taliesin (Companion App)_ in
  Settings — entry points stay disabled with a tooltip until it's set. Taliesin runs detached, so
  closing Creidhne leaves it open.

### Changed

- **Toolbar restructure** — Formulas, Damage Calculator, Lua Helpers, Exports, and Constants
  moved out of the right-aligned group into the centered group alongside the editors, separated
  by a divider. The right side is now app actions only: Settings · Launch Taliesin · About.
  _About Creidhne_ moved off the Settings page onto the toolbar behind an info icon.

## [1.3.0] - 2026-04-18

### Added

- **Damage Calculator** — a new top-level page for previewing castable damage output before
  shipping XML changes. Per-player test harness with a modal editor (persisted in
  `constants.json`), formula picker with optional castable/weapon/override inputs, Low/Avg/High
  roll evaluation via a hand-rolled NCalc-subset evaluator, and per-player level-sweep
  sparklines. Castable `ACQUIREDLEVEL` and weapon damage ranges autopopulate from the index.
- **Lua authoring environment** — everything needed for IntelliSense on Hybrasyl server scripts
  in VS Code: 20 auto-generated type stubs (1,249 lines) covering `HybrasylUser`,
  `HybrasylWorld`, the dialog DSL and more; a `.luarc.json` template wiring the sumneko Lua LSP
  to them with all magic globals (`world`, `origin`, `source`, `target`, `player_response`,
  `this_script`); a one-click "Install Lua types" button on the Lua Helpers page to deploy both
  into `world/scripts/`; open-script buttons wherever a script is referenced; and an NCalc-aware
  transpiler that saves the current formula set to `formulas.lua` as a usable Lua module.
- **Hybrasyl asset pack support (`.datf`)** — the client install directory can ship custom
  PNG-based packs that override vanilla Dark Ages EPF assets, shipping with `hybicons.datf` (335
  spell + skill icons) and `hybnations.datf` (96 nation crests). A `Vanilla | Hybrasyl` toggle
  appears in the icon and nation crest pickers when a pack is installed, editors preview both
  side by side when each covers the same ID, and pack-only IDs (e.g. `spell0300`) become
  pickable in Hybrasyl mode. The toggle persists across sessions.

### Changed

- **Major dependency sweep** — Vite 6 → 7, `@vitejs/plugin-react` 4 → 5, react-window 1 → 2
  (full API migration across all 9 picker dialogs and the shared file list panel), and MUI 7 → 9
  including a codemod pass migrating `*Props` shortcuts to the `slotProps` API.

## [1.2.0] - 2026-04-15

### Added

- **Spell Books** — a new tab on the Constants page for creating named collections of castables
  via a dual-list picker. Saving writes the book to `constants.json` **and** propagates its name
  as a category onto each selected castable's XML, so BehaviorSets can reference it immediately.
- **Formula "Used by" panel** — the Formula Editor now shows chips for every castable and status
  that references the formula you're editing.
- **Index build progress** — a compact top-left status pill reports scan progress in real time.

### Changed

- **Index rearchitecture** — world indexing moved into a dedicated shared package,
  [`@eriscorp/hybindex-ts`](https://www.npmjs.com/package/@eriscorp/hybindex-ts), consumed by
  both Creidhne and Taliesin; per-type index files (`castables.json`, `items.json`, …) replace
  the monolithic `index.json`, with the legacy file migrating silently on first load; and builds
  now run off the main process via Electron `utilityProcess`, so full scans on large libraries
  no longer freeze the UI. ⚠️ **Existing libraries need an index rebuild** to populate the new
  per-type layout.

## [1.1.0] - 2026-04-14

### Added

- **Formula editor: phase 2** — a settings modal with budget modifier, coefficients, and
  patterns; pattern-driven editors for Base Damage, Weapon Damage, and Stat Block; castable and
  status reference with auto-load; plus a coefficient calculator, the full NCalc variable
  catalog, clean formula assembly, a hand-edit toggle, and per-formula global overrides.
- **Sprite pickers** — all in-scope pickers shipped: item sprite, color swatch, sound, spell
  effects, display sprite (khan), NPC portrait, spell/skill icons, and nation crest.
- **Update alert** — Creidhne checks GitHub Releases on startup and tells you when a new version
  is out, with a link to the release page. A manual "Check for updates" button lives on the
  Settings page.
- **Reference side panel** — a right-side collapsible panel for read-only lookup of any entity
  without leaving your current editor, with a type dropdown and searchable autocomplete.
  Castable, status, item, and creature get formatted summary views; the other 9 types fall back
  to raw XML.

### Changed

- File lists now show the inner `<Name>` as primary text with the bare filename as a muted
  subtitle when the two differ, and the filter matches either — searching "ard sal" finds
  `wizard_psp_ard-sal.xml`. ⚠️ **Existing libraries need an index rebuild** for the name-based
  filter to work.
- Large lists (2,000+ items) render smoothly via virtualization.

### Fixed

- A "no items found" flash on initial load, replaced by a loading spinner.

## [1.0.0] - 2026-04-11

Initial release.
