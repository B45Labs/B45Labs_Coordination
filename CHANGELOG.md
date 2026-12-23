## Changelog
All notable changes to this project will be documented in this file.

This project adheres to [Semantic Versioning](https://semver.org/) and follows the [Keep a Changelog](https://keepachangelog.com/en/1.0.0/) standard.

---

## [3.1.0] – 2026-12-22

> Six new commands, a new Find and Replace window, a Model Audit that reads your own checklist,
> and many refinements and fixes.

### Added

- Check Standards is new on the QA/QC panel, right after Check Annotations. It lists every text
  type and tag type of the project with how much each one is used, so you can see which ones are
  never used. Look at the whole project or only the current view, and the window stays open while
  you work: the scope follows the view you activate and a refresh button reads the model again.
  Every type carries a badge (Equal, Different, Unique, Not analyzed): types whose settings are
  identical and differ only by name are marked, and the side panel compares the types you select
  value by value, including what is drawn inside tag families. Replace one or several types with
  another type of the same category in one Undo, right-click a type to select its instances, open
  a view that contains it, rename it, copy its name or delete it when unused, and press Purge to
  remove every listed type that nothing uses.
- Smart Purge is new on the Model Management panel, right after Parameter Control. It finds what
  is unused and shows why, instead of purging blindly: view templates, view filters, fill and line
  patterns, text and dimension styles, imported DWGs, families and materials (materials
  need Revit 2024 or newer; families are offered on Revit 2023 too). Step 1 picks the categories, grouped like Revit's Purge
  Unused. Step 2 lists Safe, Chain and Risky items with the reason for each, shows what depends on
  an item before it is deleted, and removes every nested level in one Undo step. Check patterns
  deeply reads every loaded family on demand to decide fill and line patterns, shows its progress
  and can be cancelled. Counts follow Revit's own Purge Unused, so Smart Purge, Check Model Health
  and the B45 Labs | Connect tools give the same numbers, on Revit 2023 as well.
- Clear Cloud Cache is new on the Model Management panel, after Smart Purge. It lists the cloud
  models cached by every Revit you have installed and moves only the ones you pick to a backup
  folder; restore or delete the backup later. Models open in Revit cannot be cleared, and it works
  with no document open. A box on each Revit version header ticks all of its models, rows can be
  selected with Shift, Ctrl or Ctrl+A and ticked together with Space, and several backups can be
  restored (one per Revit version) or deleted at once.
- Crop Region Style is new on the Documentation panel, between Create Sheets and Sync Issue Date.
  Set the line weight (1 to 16), line pattern and color of the crop region lines for the whole
  project in one small dialog, pick the color in the Windows color panel, and show or hide the crop
  region in the view types you tick. Apply to the entire project, the active view or the views on
  the active sheet. Views whose view template controls the crop region are left alone and reported.
- Batch NWC Export joins the NWC View split on the Clash Analysis panel: export many Revit models
  to NWC in one run, from files, whole folders or open models. Models with no 3D geometry and
  models of another Revit version are marked Skipped, every Navisworks exporter option is
  available (NWC view or entire model, convert linked files, faceting factor 1 to 10), Esc stops
  between two models, the last batch can be resumed and the result saved as an Excel report.
  Models are never saved.
- Batch PDF Export is new on the Documentation panel: export the sheets of many models to PDF in
  one run. Choose all sheets, a sheet set or ticked sheets per model, one PDF per sheet or per
  model, build file names from sheet and project information or from a saved Revit PDF setup, and
  see them before exporting. Esc stops, the last batch can be resumed and the result saved as an
  Excel report. Models are never saved.
- Model Audit can import your own checklist. Press Import your checklist in the Template tab and
  give an Excel, Word or PDF file to an AI app. With any AI app, it writes a .b45audit file that you
  load with Import the file. With B45 Labs | Connect, the proposed categories and rows arrive in a
  Proposed checklist card where you press Apply, or Discard to throw it away; nothing changes until
  you apply (the card needs the next B45 Labs | Connect release). Rename a row or category, and
  remove a category that still has rows: the rows go to Removed rows with their answers kept.
  Right-click one or several rows to set the status, clear answers, copy rows, accept or reject a
  suggestion and open the comment. Items checked in Navisworks now say so, and the score card shows
  how many are still waiting.
- Check Elements has Compare Types for walls, floors, roofs and ceilings: it shows which types
  have the same layers under different names, compares them layer by layer and can move the
  elements to the type you keep.
- Create Sheets has a new column, Revisions on Sheet, that assigns existing project revisions to a
  sheet by number or exact description (several separated by a semicolon). Revit then fills the
  current revision, its date and its description, so a sheet index that lists them works. The
  window also shows the sheet numbers and names your fields will produce while you type, and the
  Print Set field shows an example.
- Place on Existing Sheet and Copy Detail Sheets can take a reference Revit file from disk as the
  source with the new Open file button; the file is read in the background, closed again and never
  changed. Place on Existing Sheet also lists the drafting views, legends and schedules that are on
  no sheet (a Not on a sheet row) and offers the current model as a source. Select rows with Ctrl
  and Shift, on the row or on its checkbox.
- Check Annotations can select every empty tag in one click and delete them after a confirmation
  that shows the count and the tag types. Check Model Health opens a Workset Distribution window
  (elements, percent and links per user workset, with a few alerts). Check Model Version has a
  Model Info button that shows what can be read about a file without opening it.
- Find and Replace share one window. Find opens it in Find-only mode and Replace adds the Replace
  with field. Filter the results by sheet and view type, see the whole text with every match
  highlighted (Before and After in Replace mode), ignore accents, select several results with Ctrl
  or Shift and replace them in one Undo. Replace All acts on the rows shown and always asks first.
  Tag text and room numbers are Find only, and linked models are not searched.
- Send Feedback is back on the Help panel with a new icon.
- Every text box and dropdown shows an example of what to type, in all five languages, and the
  typing cursor sits right before it.
- The commands of the Documentation panel (Sheet / View Navigator, Move Views and Elements, Copy to
  Another Sheet, Create Sheets, Crop Region Style, Sync Issue Date, Copy Detail Sheets, Place on
  Existing Sheet, Batch PDF Export, Find, Replace and Check Spelling) now show a short notice, in
  the tooltip and in the window, that they are moving to B45 Labs | Production and will no longer
  be part of B45 Labs | Coordination from the next version.
- The Connect panel has a new AI Requests button. It is one switch for every B45 Labs product on the
  computer, it is off until you turn it on, and its window follows the plug-in language. B45 Labs |
  Connect reads the switch, so it takes effect with the next B45 Labs | Connect release.
- Prepared for the next B45 Labs | Connect release, which this installer does not include: Claude
  Desktop gets one entry, b45-connect, and Enable in Claude Desktop also writes the folder that
  newer Claude Desktop versions read; the commands copied for other AI apps ask for the tools that
  create things; all B45 Labs | Connect tools, Allow always in this session and Automatic are in
  the release build (each change still asks in Revit, and only requests that create something new
  can go without a card); an AI app can make 30 change requests every 10 minutes (it was 6); and
  the read tools find_texts and check_spelling and the ask-first tool propose_replace_texts become
  available.
- Tips & Tricks shows each product of the B45 Labs suite with an overview, its changelog and a See changelog button.
- Join the waiting list for B45 Labs | Production from Plug-in Info or Tips & Tricks: leave your e-mail and we will tell you when it is out.
- Clear Cloud Cache can apply your answer about one model with changes not synced to all the remaining ones at once.

### Improved

- The update popup opens over the Revit window and is rounded again. Plug-in Info has a new
  layout: the version and update state of this plug-in, the B45 Labs suite with the state of each
  product, and the release notes inside the window. The B45 Suite window offers B45 Labs | Connect
  like the other products.
- NWC View and Export (Clash Analysis) now writes the NWC file itself instead of opening Autodesk's
  Navisworks export dialog: it asks only where to save, uses the export options saved by B45 Labs
  (the same ones as Batch NWC Export, with a button for them in the first window) and ends with
  Open file and Show in folder.
- Clash Report Converter writes PDF as well as Excel (a question after you pick the reports), in
  landscape, with the B45 Labs footer. The PDF needs Microsoft Edge and carries no paths from your
  computer.
- Check Model Health counts unused families and family types the way Revit's Purge Unused does, so
  tag, profile, nested and title block types are no longer counted as unused.
- Sheet / View Navigator has shorter buttons, no stray blue line, and expands on the same monitor.
- Get Element Coordinates shows the Command Hint Bar while it waits for a pick.
- Clash Detector results and ignored warnings now live in your reports folder, in a subfolder for
  each person, so Erase my data no longer takes them. Without a reports folder nothing changes,
  and older files are still read and never deleted.
- Check Elements calls the level of a wall Base Level.
- Windows are consistent: Cancel or Close on the left and the confirming button on the right, pill
  buttons, tabs that slide to the option you pick, centered checkbox columns, and button groups
  that keep their highlight inside the outline.
- The installer asks on every run whether to install for only you or for all users, updates
  included, and a silent install stops with an error instead of waiting on a message box.
- Klash, the mascot, is a pocket robot with a B45 Labs hard hat. A game error closes only the game
  window and no longer closes Revit.
- Update links open only trusted B45 Labs pages, CSV exports can no longer run as spreadsheet
  formulas, and files over 50 MB inside a BCF are skipped.
- The licence agreement (all five languages) and the privacy policy shown by the installer are
  updated.
- Model Audit: Model info opens a window you can keep beside the audit, with the file name, full
  path, size, last saved, Revit version, links and project data. Change folder, next to the storage
  path, changes the folder for your reports from the audit window; reports already saved stay where
  they are. What the AI wrote (suggestion, AI note and AI evidence) is shown on blue cards.
- Progress bars now have the same look in every window.
- In Plug-in Info, Release Notes now opens the product's changelog on the website and Check Updates opens the downloads.
- If the product is installed only for you, choosing All users in the installer now replaces that installation and keeps your settings and data.

### Fixed

- The add-in's main and shared DLL files are now digitally signed. Some of them were not signed in the
  previous release, which made Windows or security software warn about them.
- Error reports no longer carry the text of Revit's error messages or file names with spaces, and
  the same error is recorded at most 5 times a day.
- Messages on screen no longer replace a word that happens to match your Windows user name.
- Text note formatting (bold, italic, underline, lists) is kept when you replace text in Find and
  Replace and in Check Spelling.
- A file that is still open in another program (worksets list, dictionary, presets, BCF, clash
  report) is read as last saved instead of failing.
- A Model Audit standard (.b45audit) written by another version or by an AI app is no longer
  rejected as not a standard.
- Change Language and the three-choice dialogs no longer have an empty band on the right and at
  the bottom.
- In Portuguese, Spanish, French and Russian the ribbon labels of Place on Existing Sheet (and of
  Copy Detail Sheets in Spanish, French and Russian) break onto two lines like in English, and the
  search hints and preview placeholders of the two sheet windows are easier to read.
- The last page of the installer no longer shows a stray ampersand in Click Finish.
- When the theme changes between light and dark while a window is open, the whole window now
  follows. Before, part of it could keep the old background and leave text hard to read.
- Windows Installed apps now shows the product's icon.
- About Me: the hidden mascot and mini games are no longer cancelled by one key press too many, Shift or Caps Lock, and the mascot can be called again after Alt+F4.

### Notes

- Full support: Revit 2023, 2024, 2025, 2026 and 2027
- Smart Purge offers materials on Revit 2024 and newer; families are offered on Revit 2023 too.

---

## [3.0.0] – 2026-11-15

> A new look for every window, Clash Detector, Check Elements, Model Audit and Send Feedback,
> plus many refinements and fixes.

### Added

- A new look for the whole plug-in, in every window: QA-QC, Model Management, Clash Analysis,
  Documentation, External Tools, About Me, My Profile, Plug-in Info, Change Language, Visible
  Modules, the progress card, notifications, Welcome, Update Required, the Tips & Tricks frame,
  Sheet / View Navigator and the Parameter Control sub-forms. Windows are frosted glass with
  translucent cards, rounded tables with no vertical lines, pill buttons with outline icons at
  one common height, segmented tabs and a status bar at the bottom. They follow Revit's light
  and dark theme, and switching theme updates open windows at once.
- Clash Detector is new on the Clash Analysis panel: clash detection inside Revit. Pick
  categories in a matrix, set the tolerance, include linked models and run Duplicate or Hard
  tests. Results come as a grid you can group by Element A, Element B or proximity, with
  statuses (New, Active, Reviewed, Approved, Resolved) saved as you set them, and they stay
  after you close the window. Review a clash, a group or the whole test in the model: elements A
  and B get their own colors, the rest of the model ghosts with a slider, you can isolate, add a
  section box or clash box and choose a black, white or Navis Style background, and Restore view
  puts the view back exactly as it was. Place sphere inserts a Clash_Sphere marker at the
  selected clash (or one per group), Place all covers every clash in a single Undo, and Schedule
  opens the Clash Map schedule. The Dashboard charts one test or all tests together: a status
  donut, severity bars, the elements hit most, open and closed counts run by run and a
  comparison with the previous run. Give each test a primary discipline from a list you edit in
  Settings, and a By discipline card shows each discipline's clashes by status and the average
  days to close them. Export a test as BCF with a snapshot of each clash, import a BCF in the
  BCF tab to browse its topics, select their elements and change their status, and find HTML,
  XML and CSV reports on the Report tab. Right-click a test to Run, Update, Run All, Duplicate,
  Delete, Export Report or Export BCF, and switch each ignore rule on or off with its Enabled
  checkbox.
- Check Elements replaces Check Walls in the QA-QC panel, in the same place and with the same
  icon. It checks six categories from one window, chosen in a Category selector: Walls, Floors,
  Roofs, Ceilings, Doors and Windows, each with its own columns and filters. The filters list
  every possible value (every phase, all six wall functions, Yes and No) even when nothing uses
  them yet, and the filter view you chose is remembered. Everything Check Walls did is still
  here: edit the top constraint (including Unconnected), offsets, Room Bounding and phases in
  the grid, color walls by Problems (red for top not connected, orange for no base level,
  magenta for Room Bounding off), isolate, and export to Excel and PDF, where two or more
  selected rows export only those rows. Top Extension Distance shows why a cell is locked
  instead of accepting a value that Apply would reject, Apply is one Undo, the colors you pinned
  come with you, Function and Structural included, and F1 opens the Check Walls page. Visual
  Analysis colors elements by type, level, workset, phase or Revit warnings and the legend
  selects them. Isolate Selected follows the colors you highlight and has a go-back arrow like
  Isolate Filtered, Reset is the one button that shows everything again, and a gear opens
  per-value color settings.
- Check Spaces now says what is wrong with each space: unplaced, redundant, duplicate number,
  missing or default name, no HVAC zone, zero volume, top below base, no Space Type, and
  occupiable with no people. An Issues column with severity chips, an Only with issues filter, a
  count and Export Excel turn it into a check.
- Model Audit is new on the QA/QC panel, right after Check Model Health: a formal audit of the
  open model against a weighted checklist. Every item gets a status (Compliant, Partial,
  Non-compliant or N/A), a Total and a Partial score follow, and each report is kept as history,
  with the checklist exportable as a .b45audit standard and the report as Excel or PDF. With B45
  Labs | Connect installed, your own AI can fill the checklist as suggestions you accept or
  reject.
- One storage folder for what B45 saves. Plug-in Settings has a new Storage folder row. Export
  save dialogs (Check Model Health, Parameter Control, Create Sheets, Export Worksets, Check
  Spelling, Model Progress and more) open in it, Clash Detector reports and Clash Report
  Converter files are saved there without asking, and Model Audit will not run without it.
- Send Feedback is new in About Me: suggest an improvement or report a problem to the B45 Labs
  team without leaving Revit. Name, company and e-mail are optional. It always sends your
  message, the product, plug-in and Revit versions, your language and a random install ID. The
  diagnostics box is off by default and, when ticked, adds your system and the last error. Never
  your project or model files.
- NWC View is now a split button on Clash Analysis: NWC View stays the default click, and NWC
  View & Export prepares the view and then opens Autodesk's own Navisworks export, where you
  choose the file. The setup window runs every time, so phase, phase filter and design options
  are confirmed before each export.
- Plug-in Info shows the latest version beside yours for each product (Up to date, a version
  available with a download link, or Latest version not checked), and tells you whether Revit
  itself is up to date from the update list Autodesk Access already keeps, and when an update
  exists the link opens Autodesk Access, so you update Revit from the official source. It says
  so when Access has not checked recently or is not installed.
- The update popup can now download the new installer in the background, check it and open it:
  click Update, watch the percentage, then click Install now. Anything unexpected falls back to
  the download page. It appears for releases published with an installer link and for products
  installed with the B45 installer.

### Improved

- Check Spaces shows everything the Properties palette shows: General adds Perimeter, Unbounded
  Height and Computation Height, Loads adds Condition Type, Construction Type, Occupiable,
  Plenum and the HVAC and Other loads per area, and new Airflow and Lighting tabs hold the rest.
  Number and Name stay in view while you scroll sideways.
- Mark for deletion and Cancel deletion are on the right-click menu of Check Rooms, Check Areas,
  Check Spaces and Check Levels, for one row or a Ctrl or Shift selection. Cancelling a deletion
  no longer needs Reload, which threw away every other change you had not applied. Duplicate is
  on the right-click menu wherever a window can duplicate.
- When a table is empty, the status bar now says why: the model has no rooms, areas, levels,
  elements or spaces, nothing matches your search or filters, or two snapshots have no changes.
  Check Rooms, Check Areas, Check Levels, Check Spaces, Check Annotations, Model Progress,
  Parameter Control and View Standards all do it.
- Notifications from every B45 product stack one above the other in the corner of Revit instead
  of covering each other, each one names its product (for example Coordination update
  available), and the extra outline around them is gone. They are anchored to the Revit window
  and use the new look.
- NWC View asks for the name, phase and phase filter before it builds the view. The name starts
  as #NWC_View and can be changed, the view stays recognized after a rename, an existing view
  reopens on its own settings, and when the model has design options the window lists them,
  shows which option is the primary one in each set and reminds you to review them in
  Visibility/Graphics before you export.
- Upgrade Model Version saves faster because it no longer compacts each upgraded file, and its
  ribbon tooltip now says it also detaches models from central or removes worksharing in a
  batch. The Don't load Revit links option now covers links stored in Autodesk Docs too.
- Check Rooms marks a typed Number, Name, Base Offset, Top Level or Top Offset in blue italic
  until Apply writes it, as Check Elements does. Check Spaces now explains a redundant space
  correctly: another space already fills the same enclosed region.
- Every Reload and Refresh button is the same blue refresh icon, and every Highlight button is a
  blue icon with a tooltip, placed to the left of Refresh. Deselect All, Unselect All and
  Uncheck all now read None (or its translation) in all five languages. Check Parameters keeps a
  quiet icon for the tab and a blue one for everything.
- Português, Español, Français and Русский fit better: texts that were still in English are
  translated, text buttons grow with their label, columns are sized for longer words, window
  titles match the ribbon names, the built-in B45 Default profile is described in your language,
  and dates follow the plug-in language instead of the Windows regional setting.
- If your Revit language has no translation (German or Japanese, for example), the plug-in uses
  English and Change Language says so, while the list stays open to pick any available language.
  The language you pick is shared by every B45 product in that Revit session, and the BETA label
  on the translated languages is gone. If you find a mistake or an inconsistency in your own
  language, tell us with Send Feedback in About Me.
- Tips & Tricks no longer blocks Revit: the window stays on top while you keep working, clicking
  the button again brings the open window forward instead of opening a second one, and its frame
  matches the new look.
- Plug-in Settings opens its list right under the button you clicked, even with several B45 tabs
  on the ribbon, and Visible Modules lists the Clash Detector button so you can show or hide it.
- Commands that only make sense in a project are grayed out in the family editor instead of
  opening and failing, and seven buttons (About Me, My Profile, Change Theme, Change Language,
  Plug-in Info, Docs and YouTube) stay enabled when no document is open.
- Every change B45 makes appears in Revit's Undo list as B45 Labs - followed by the action name,
  including Clash Map, the NWC view, Survey Point, Project Base Point and Internal Origin
  toggles, Import Worksets, Clear Painted Faces, sheet placement, Sync Issue Date and Unlock
  Family Shared Parameters.
- Resize Spheres always shows a radius, taken from the spheres already placed, the loaded
  Clash_Sphere family or a default, and follows the project's length unit: inches, meters,
  centimeters or millimeters. It used to show millimeters in every metric project.
- Before a change Revit cannot undo in a workshared model, B45 tells you. Renaming a view or a
  level, or deleting a family, erases Revit's whole Undo history there, so Check Levels, View
  Manager and Create Sheets ask first, and Model Size no longer promises Ctrl+Z.
- Dropdowns inside table cells (Check Spaces, Check Levels, Check Rooms, Check Elements, View
  Manager, My Profile) share one control: the list is never clipped, grows to the longest item
  and scrolls cleanly, and the dropdown looks the same in the light and dark themes.
- Check Coordinates opens with every card and the list of links that are not aligned already
  expanded, and its cards have a visible outline.
- Every link the plug-in opens, and the footer of every Excel and PDF export, now name
  www.b45labs.com directly, which removes a redirect and matches the website's canonical
  address.

### Fixed

- A change that did not go in is no longer shown as applied. Check Rooms, Check Spaces, Check
  Areas, Check Walls, Check Parameters and Check Levels report every change on its own (Applied
  34 of 40), with a Details link saying why the other 6 did not go in. They stay pending so you
  can fix and apply again, and each Apply is one Undo.
- After Change Language, open windows relabel on the spot (Check Rooms, Spaces, Areas, Grids,
  Elements, Annotations, Monitored Elements, Model Health, Clash Detector, View Manager, Create
  Sheets, Check Spelling, Find, Sheet / View Navigator and more), and so do ribbon panel titles
  and stacked buttons. Dialog titles no longer keep the first language of the session.
- Editing Top Extension, Phase Created and Phase Demolished on walls failed without a word on a
  non-English Revit. It now works in every Revit language, and Function is read-only because it
  belongs to the wall type.
- Numbers are never misread. A value such as 2,60 typed in a project that uses a period for
  decimals could be written as 260 by Import Parameter Value, Import Table by Key, Check
  Parameters and the Check Rooms, Check Spaces, Check Walls and Check Levels grids. An ambiguous
  number is now refused with an example in the project's format, and clearing a number no longer
  writes 0.
- Changes always go to the model you checked. Check Parameters and the Delete family button in
  Model Size used to write into whichever model was active. If you switch models before
  applying, nothing is written now, and the window tells you to switch back.
- Check Walls, Check Rooms and View Manager used to close and drop changes you had typed but not
  applied. Close and Esc now ask whether to apply, discard or go back, as Check Levels already
  did. Check Levels also warns before a level takes its views with it, and OK there no longer
  drops your edits.
- Typing in tables works like Excel. The first key opens the selected cell, a fast burst keeps
  every character, and typing a name never edits another row first. In Check Spelling, typing
  over a suggestion replaces it instead of adding to the end. Edit boxes in Check Spaces, Check
  Rooms, Check Levels and others take the keyboard at once.
- Check Spaces renames spaces again, because the Name column no longer carries the number, and
  its Space Type column now lists the model's Space Types instead of a hidden value. Occupants,
  Lighting and Power that Revit calculates from the Space Type are locked and say where to
  switch them to a typed value.
- Update notices and announcements work as designed again. A date check shared by every B45
  product always failed, so announcements never appeared, Coordination always used its older
  update check, and the once-a-day limits on the update notice ran on every start.
- Coordination installs on Windows accounts with an accent in the user name, such as Usuário.
  The installer used to write a manifest Revit could not read, and Revit opened with an assembly
  does not exist error. The manifest now uses a relative path, and running the new installer
  over a broken install repairs it.
- PDF and Excel exports no longer fail on Revit 2025 and later when another add-in ships its own
  copy of the PDF or Excel library, which stopped Check Model Health, Check Coordinates and
  Export Worksets with a strongly-named assembly or ClosedXML error. B45 now runs its report
  writers in a private load context.
- Importing a report in Clash Map could make your own model disappear from your default 3D view,
  because the form picked the project's first phase. It now lists the newest phase first and
  only ever raises the view's phase. If a 3D view was already affected, set its Phase property
  back.
- Clash Map reads the test name of a report made by Clash Report Converter again, instead of the
  issue-date line, and its Summary follows the status filter back to All. Re-run Clash Map on a
  report to rewrite the markers.
- Deselect All clears every tick in Check Rooms, Check Areas and Check Spaces. It used to skip
  rows marked for deletion. Unticking does not cancel the deletion: the row stays struck through
  and Apply still deletes it.
- Import Table by Key: Header row is the row number you see in Excel, even with a blank row
  above the table, and the window suggests the first row with two or more filled cells. Import
  reports no longer count applied and failed cells a second time as skipped.
- Model Size follows Ctrl+Z: after you delete a family from the list and undo it in Revit, the
  family comes back to the list, and a family that leaves the model leaves the list.
- The initials badge in About Me and My Profile follows your Preferred Name, then your Full
  Name, so Ana Souza shows AS. The Rename Selected button in Check Model Version, and Start
  Upgrade in Upgrade Model Version, now show their whole caption in every language.
- Your Visible Modules choices survive an update. The protected build wrote the settings file
  with scrambled keys, so a choice could reset every time the plug-in updated.
- Get Element Coordinates now says so when the model has no usable project location, instead of
  failing with Object reference not set to an instance of an object after you have picked an
  element.
- Hovering a dropdown inside a table row no longer paints a white box over the row, and on a
  selected row the dropdown arrow now turns white on the blue selection. This affects Parameter
  Control and the other windows that share the in-cell dropdown.

### Notes

- Full support: Revit 2023, 2024, 2025, 2026 and 2027
- Check Walls is now Check Elements, and Clash Detector sits on the Clash Analysis panel. Both
  appear after you update, and Visible Modules can hide Clash Detector.
- You update to this version through the download page as usual. The one-click update popup
  starts working from the update after it.

---

## [2.2.0] – 2026-10-01

> Check Grids, Copy/Monitor read in both directions, Tips & Tricks, reports that are real tables,
> the sheet tools reworked, and translations reviewed end to end in Portuguese, Spanish, French
> and Russian.

### Added

- Check Grids: a read-only check of every grid, compared with your linked models one link at a
  time. Each pair shows its position from the Project Base Point, the offset and rotation between
  them, and whether it matches, moved, rotated or exists on one side only. A second tab lists
  grids with no scope box, unpinned grids, duplicate names, gaps in the numbering and grids off
  the building's own axis. Click a row to light the grid up in the model, double-click to fly to
  it, and Reload after you fix.
- Tips & Tricks: a new first button in the Help panel with short videos, articles, product news
  and the whole B45 Labs suite. The content comes from b45labs.com, so new tips arrive without
  updating the plug-in.
- My Profile: User Profile has a friendlier name, a new switch decides whether B45 Labs mentions
  its other products, and the export accent colour gains a swatch and a Pick button that opens
  the Windows colour picker.

### Improved

- Check Monitored Elements shows both directions: what your model monitors and what the links
  monitor in yours, on two tabs, with a search box and From / To columns that name each model by
  its title. Levels and grids are hidden unless you ask for them, a status line says when an
  unloaded link could not be read, and Paint in View now paints walls, floors and columns red in
  plans and sections, with a Hide links while painting option so the link's original does not
  cover the result.
- Upgrade Model Version can skip Revit links, which is much faster on a linked set, and no longer
  gives up on a model because of one broken element: with Auto-dismiss on, Revit's default fix is
  applied and listed on the row. That fix can delete the broken element from the upgraded file,
  and the option says so when you turn it on. A row that still fails shows Revit's own error
  message.
- Upgrade Model Version: the worksharing choices now say what they do (a new central with all
  worksets open, a new central with worksets closed, or no worksharing), the result is saved as a
  new central and your original central is never modified. Settings is now Output Folders, and
  the Rename panel can be dragged wider, here and in Check Model Version.
- Place on Existing Sheet · Select in model: picking on the source sheet is now the selection.
  The pick opens on what is already checked, highlighted on the canvas, Ctrl-click adds and
  Shift-click removes, and every sheet you touched ends up with exactly what you picked.
- Place on Existing Sheet: the Content list reads like the printed sheet, with a Detail column
  for the detail number and the Title on Sheet as the name. The search matches the printed
  caption, the view name, the detail number and the sheet number.
- Place on Existing Sheet: the destination model is picked from a dropdown with its own Show
  selected only filter, linked models stay hidden behind a Show linked models toggle and are
  never offered as a destination, the three columns and the two preview rails can be resized and
  remember their widths, and any sheet or detail opens in a large zoomable preview.
- Copy Detail Sheets gets the same large preview, hides linked models from the source list, and
  opens with the preview closed and Auto preview off.
- Copy Detail Sheets and Place on Existing Sheet: checking a source sheet no longer checks
  everything on it. The content starts unchecked and you check what you want.
- The Model Health report is a real report: headline numbers, a table per block, and the warnings
  in one table with the full sentence wrapped. View and schedule breakdowns are grids instead of
  long lists.
- The Check Coordinates export is a real report too: a summary of aligned links, a linked-models
  table that says Aligned or Check for each point, a difference block for every point that fails,
  and the Survey Point and Project Base Point values in the main model's units.
- Exported workbooks are easier to print: table reports get capped columns, wrapped text and a
  one-page width, and every workbook carries your company name beside the logo.
- Clash Map shows a Summary beside the status filter: test name, tolerance, distance range and
  clash counts. The schedule's total row now reads Total Clashes, the right-hand block can be
  dragged wider, and the window opens centred on Revit.
- Sheet Navigator follows the Revit window instead of holding a spot on the screen, and Reset
  position brings that anchoring back. The ribbon button now toggles it, opening or closing it in
  one Revit does the same in every other Revit you have running, and Esc no longer closes it.
- Check Walls colour settings end in Cancel, Reset and Apply, with surface, lines and
  transparency per value.
- Check Levels: the Tag column is now Alerts, and a level that is both a duplicate name and a
  duplicate elevation no longer shows its second badge cut in half.
- Move Views: the destination sheet picker opens with no sheet selected, so a distracted OK can
  no longer move your views to the first sheet in the list.
- One look for every notification, anchored to the Revit window instead of the corner of the
  screen.
- The plug-in follows Revit's theme by default, and its dark theme now matches Revit's own
  panels.
- Minimize, maximize and close look and behave the same in every window.
- Everything added in this release was reviewed in Portuguese, Spanish, French and Russian.

### Fixed

- Check Levels showed Non-Monitoring on every row when the other disciplines monitor your levels.
  It now reads Copy/Monitor in both directions and says which side holds the relationship.
- Sheet Navigator did not come back when you reopened Revit.
- Select in model, in Place on Existing Sheet and Copy Detail Sheets, never actually opened the
  source sheet. It now switches to the source model, opens the right sheet and brings the picker
  back where you left it.
- Open Sheet in the right-click menu of both sheet pickers did nothing.
- Match by number in Place on Existing Sheet did nothing until a destination sheet was checked.
  It now reads the numbers from the source sheets you checked and reports what it matched.
- Selected rows in Place on Existing Sheet and Copy Detail Sheets showed black text on the blue
  selection in the light theme.
- Check Model Health stopped with "The view type does not support Visibility/Graphics Overrides"
  on models with certain view types.
- Check Coordinates failed with "Object reference not set to an instance of an object" on a model
  whose project location could not be read. One unreadable link no longer aborts the report.
- Check Coordinates: the default coordinates warning could not be dragged and always drew a
  scrollbar with nothing to scroll.
- Check Walls "Apply as I open views" could paint the view you had just left. When it has nothing
  to paint, the status bar now says why.
- Importing a clash report that B45 produced listed the report's own footer as two clashes.
- A spreadsheet still open in Excel failed to load in the Check Parameters Preset Manager, in
  Import Table by Key and in the Clash Map preview. All three now read it while Excel holds it.
- Chinese, Japanese and Korean text, and status marks such as ✔ and ✖, printed as empty boxes in
  exported PDFs.
- PDF export on Revit 2023 and 2024 could fail with a strongly-named assembly error when another
  add-in had loaded its own copy of the PDF library first. B45 now loads its own copies at
  startup, which makes that conflict much less likely.
- Selected rows were unreadable, or used the Windows highlight instead of the B45 selection, in
  Move Views, Model Progress, Check Parameters, Check Model Version and Upgrade Model Version.
- Check Model Health's Overview and Size Breakdown could only be dragged by the title text.
- Maximized windows spilled past the work area, and the maximize button went blank in three
  windows.
- Preview images were left behind in the temp folder after every session.
- The installer no longer deletes your settings in %AppData%\B45Labs when it upgrades, and
  uninstalling Coordination no longer removes the Library's folder or the shared preferences
  (logo, company name and colour).
- The About window's copyright line named a company that does not exist.

### Platform
- Full support: Revit 2023, 2024, 2025, 2026 and 2027.

---

## [2.1.1] – 2026-08-08

> Repairs 2.1.0: PDF export threw on Revit 2023 and 2024, Check Levels reported differences
> that were not there, and renaming a parameter re-filed it under the wrong group on any
> non-English Revit. The parameter group becomes editable, the parameter template arrives
> ready to fill in, and Check Spelling opens in the language you are working in.

### Fixed

- **PDF export on Revit 2023 and 2024 threw on every run.** Check Coordinates, Model Report
  Card and every other PDF output failed with a missing-assembly error. The Autodesk App Store
  security pins moved four bundled Microsoft libraries to a newer major, and .NET Framework
  does not roll forward across one: a Revit 2023 or 2024 session asked for the old identity and
  was refused. Revit 2025 and newer were never affected. The add-in now supplies the matching
  copy itself, for every library in the payload whose requested version differs from the one
  shipped beside it, not only the one that surfaced.
- **Check Levels reported differences that do not exist.** On the Link Comparison tab, levels at
  the same elevation could be flagged ELEV. DIFF while all three columns showed identical values
  and the difference column read 0. Two elevations are now treated as the same level when they
  are within 1/16 in, and a difference too small for the project's units to print is reported in
  inches or millimetres instead of rounding to zero.
- **Renaming a parameter moved it to the wrong group** on Portuguese, Spanish, French and Russian
  installations of Revit. The rename recreates the parameter, and the group it was recreated in
  was resolved from English names only, so every other language fell through to Data.
- **Check Annotations** dropped the duplicate-tag count from its summary line in every language
  except English.
- **Status and state colours now come from the theme palette.** Revit's Light theme no longer
  shows dark-theme colours that were unreadable on a light background, and a selected queued row
  in Check Spaces keeps its selection colour instead of mixing it with the pending-delete tint.
- **Translations caught up.** Seventy-seven strings across Portuguese, Spanish, French and Russian
  had fallen behind and were showing in English, including the whole Parameter Control cleanup and
  merge flow, the Clear View progress messages and the Sheet Navigator docking menu. Every ribbon
  button caption is now translated in all four languages, and the Spanish and Russian tooltips
  stopped referring to the Library by a name retired weeks ago.
- **Check Spelling always opened on English (US)** no matter what language Revit was running in, so
  working in Portuguese meant every note came back flagged. It now opens on the dictionary that
  matches your language, falling back to the same language when your region has no dictionary of its
  own: Revit in Mexican Spanish opens on Spanish, not on English.
- **Check Spelling** right-click menu rendered as a bright system popup in the middle of the dark
  window, and the tick-box column painted a pale box over the selected row.
- **Importing a spreadsheet still open in Excel failed outright** with a file-in-use error, in both
  Parameter Control and Import Parameters from Excel. Writing a sheet and importing it is one task,
  and both now read the file while Excel holds it. The last saved state is what imports.

### Added

- **Parameter Control, Edit**: the Manage tab's Rename / Replace becomes **Edit** and now changes
  the parameter group as well as the name. Leaving the name blank changes only the group, which is
  a single in-place edit: no values are read, rewritten or put at risk.
- **Parameter Control, Change Group**: sets the group on the whole selection at once, for models
  where hundreds of parameters need re-filing. Groups Revit knows but the previous release could
  not offer, among them Visibility, Photometrics and Title Text, are now selectable.

### Changed

- **The parameter template arrives empty and guided.** It no longer ships a sample row, which the
  import read as data if you filled the sheet underneath it, and the six columns with a fixed set of
  valid values now carry drop-downs, so a mistyped data type or group can no longer be accepted
  silently as something else. Columns lead with Parameter Name, matching the grid the template is
  read beside. Files authored with the previous template still import unchanged.
- **Edit opens holding the parameter's current name** instead of an empty box with an instruction to
  leave it blank. Leaving it as it is means no rename, so changing only the group is now the obvious
  path rather than a rule to remember. The details panel above it can be selected and copied.
- **Check Levels: the Spacing field becomes Offset, and it accepts negative values.** The field sets
  where Add and Duplicate place a new level, so it is an offset from an existing level, not a grid
  spacing, and the label now says so. A positive offset places the new level above the highest one;
  a negative offset now builds downward, below the lowest, for basements and site work. Zero stays
  rejected. The suggested default also stopped being a literal conversion: an imperial project now
  proposes 10' instead of 9' 10 1/8", a metric one keeps 3 m.
- **The installer registers as "B45 Labs | Coordination"** in Windows Installed apps, matching the
  other B45 products, so Windows no longer appends "(Current user, 64-bit)" to tell two same-named
  entries apart. Existing installs upgrade in place.

### Platform
- Full support: Revit 2023, 2024, 2025, 2026, and 2027.

---

## [2.1.0] – 2026-08-02

> The suite gets one visual identity, colour analysis in Check Walls, branded Excel and PDF
> reports, contextual F1 help, a Parameter Control that cleans up years of duplicates, and a
> noticeably faster Revit start.

### Added

**Check Walls**
- **Visual Analysis**: paint the walls in your model by Base Level, Wall Type, Workset, Phase
  Created, Phase Demolished, Function, Structural or Problems, with a generated colour palette,
  eight presets, manual colour pinning, a transparency slider, an on-screen legend and a Reset
  that restores the original graphics. Colours show in plans and sections, not only in 3D.
- **Schedule Filters**: the single Level dropdown became seven combinable dimensions, all
  composing with the search box.
- Multi-selecting rows in the grid, or entries in the legend, selects exactly those walls in the
  model and zooms to fit; a new **Isolate Selected Walls** temporarily hides everything else.
- An opt-in **apply as I open views**, so the current colouring follows you instead of needing
  Apply in every view.

**Reports and exports**
- **Branded Excel and PDF** across Check Coordinates, Check Model Health (Overview, Elements,
  Links and Imports, Schedules, Warnings and Size), Check Parameters, Export Worksets, Model
  Progress, Clash Report Converter and Model Report Card. Several of these previously wrote a
  plain text file or nothing at all.
- **User Profile · Export Branding**: set your company name, accent colour and logo once, and
  every generated report carries them.
- **Create Sheets**: the Excel template and the export now share the full branded frame, and the
  export gained the example shared-parameter columns and how-to cell comments that only the blank
  template used to have.

**Check Model Health**
- A **Diagnostics dashboard** with a warnings triage bar splitting warnings into Critical,
  Important, Noise and Uncatalogued, and **Model Size contributor bars** showing what weighs
  around the model (links, images, families).
- **Deep Scan confirmation**: before the family scan runs it tells you how many families it will
  read and how long that should take, estimated from your own previous scans, with a
  don't-ask-again option.

**Parameter Control**
- A new **Cleanup tab** that groups parameters sharing a name, shows what each one actually holds,
  and consolidates them onto a single survivor instead of just deleting the extras. A whole ticked
  batch runs at once, with a tri-state header tick, Shift+click ranges, and a Keep column that
  says why each default survivor was suggested.
- **Merge Selected** on the Manage tab does the same for parameters that do *not* share a name,
  picked straight from the grid.
- A right-click menu on the Manage grid mirroring the toolbar.

**External Tools**
- A shared sliding **Rename panel** in Check Model Version and Upgrade Model Version, with prefix,
  suffix and find-and-replace and a live before/after preview. Applying twice never stacks the
  same suffix.
- Buttons to **add and remove files after the window is open** (Check Model Version had no way at
  all), merging picks across folders and skipping duplicates.
- Upgrade Model Version gained an **overwrite guard**: a per-row warning and a confirmation
  listing every file that would be saved over its own source with no undo.

**Everywhere**
- **Contextual F1 help**: press F1 on a ribbon button, inside an open command window, or on a
  split-button header, and the matching documentation page opens. Windows with no ribbon button of
  their own (results, breakdowns, pickers, sub-dialogs) resolve to their own page.
- **Type-ahead in every list**: click any list or grid and start typing to jump to the match.
- **Completion notifications with counts**: Parameter Control, Smart Purge, Import Worksets,
  Import Parameters from Excel, Create Sheets, Clear View, NWC View and Save Snapshot now say what
  they did instead of finishing silently or dumping a dialog.

**Elsewhere**
- **Check Coordinates**: linked-model cards are collapsible, each a status dot and name that
  expands to the detail, with Expand all / Collapse all.
- **Sync Sheet Issue Date · Stamp mode**: type an issue date and an optional first-issue date and
  write them to their own parameters. Every sheet in the filter is listed, so a first delivery
  with no revisions can still be stamped. A progress bar runs while it writes.
- **Sheet Navigator**: dock the palette to the ViewCube or any corner of the drawing area, a new
  opt-in Home button that zooms to fit (plus Ctrl+Home and Ctrl+Shift+Home), an opacity submenu,
  and it reopens docked next session if you left it open.

### Changed
- **One visual identity across the suite**: the B45 letterhead now heads every command window and
  dialog, the progress popups included, and **"Content Browser" is called "Library"** everywhere
  in the interface, in all five languages.
- **Notifications**: progress and completion share one corner of the monitor running Revit, so an
  operation visibly finishes into its own message. A command never shows both a notification and a
  dialog for one outcome. A run that ends with warnings raises an amber notification that opens
  the full report when clicked.
- **Sliding panels**: one collapsible-panel design across Check Walls, Copy Detail Sheets, Copy
  Entire Sheet, Place on Existing Sheet and Create Sheets, each remembering its state and width
  between sessions.
- **Generated files**: every file the add-in saves defaults to a `B45_` name prefix, so exports
  group together in your Downloads folder. The "Generated with B45 Labs" signature rides on row 1
  of working files you type into, and stays at the bottom of true reports.
- **Parameter Control**: tabs reordered to Manage / Cleanup / Create New / Export; the Manage
  checkbox column is gone in favour of native Ctrl/Shift multi-select; the footer Cancel is gone,
  because every operation commits as it runs; the GUID column is out of the downloadable template;
  Rename runs from a single dialog; and the Excel buttons match Create Sheets in label, order and
  height.
- **Ribbon**: Check + Upgrade Model Version, Check Levels + Check Walls, and Get Element
  Coordinates + Select In-Place Elements became stacked pairs at 24px, matching Autodesk's own
  panel proportions. Several captions were shortened or re-wrapped so they stop pushing the rest
  of the ribbon sideways.
- **Create Sheets**: the import outcome is a structured band with discrete counts and captions,
  warnings tucked behind a collapsible list instead of pushing the grid down the screen.
- **Check Parameters**: the results window pre-selects the first available model, so data appears
  immediately instead of an empty grid.
- **Plug-in Info**: shorter, the redundant text headline replaced by the logo, the content
  scrolls so the footer can never be clipped, and a new section points at the other B45 tools.
- **Translations**: 124 strings that were silently falling back to English are now translated in
  Portuguese, Spanish, French and Russian. The language picker states that the non-English
  languages are beta.
- **Downloads**: the About window's Releases button and the built-in fallback now point at the
  B45 Labs download page.
- **Uninstall**: now also removes the shared program data folder (bundled families, dictionaries)
  once no other B45 product remains installed.
- **Clash Report Converter**: stays Excel-only; the PDF output was dropped.
- **About Me**: the biography was rewritten with the real career narrative, in all languages.

### Fixed
- **Copy Project Parameters**: crashed on every run on Revit 2025 and newer, which made the
  command unusable there.
- **Check Coordinates**: the results window failed to open at all and reported a misleading
  "result window was not found"; it opens again, and a future failure names its real reason.
- **PDF export never worked**: Check Coordinates and Model Report Card always failed with "an
  error occurred while exporting to PDF" because the required fonts were never resolved.
- **Parameter Control**: exporting a project's parameter standard and importing it into the next
  project now actually works: the export wrote column names the importer did not recognise, so the
  file looked re-importable and silently was not, and the shared-parameter identifier now travels
  with it. Consolidating no longer destroys schedule columns. Delete, replace and rename identify
  a parameter by identity instead of by name, so removing the empty duplicate can no longer take
  out the canonical one with all its values. Rename accepts a forward slash again. The header tick
  box is genuinely tri-state. Reading rows on the Cleanup tab no longer enlists them in the next
  batch of deletions.
- **Check Parameters**: re-importing a previously exported report no longer discards every row,
  and no longer fails outright on a non-English interface.
- **Create Sheets**: a blank spreadsheet row no longer imports as a phantom sheet with no number
  and no name; the existing-sheets prompt no longer clips its button captions; and the preview
  grid keeps its selection highlight and B45 styling in both themes.
- **Check Walls**: Reset clears every colour, including paint left behind by an earlier Revit
  session; the phase filters list only phases actually present on walls; generated palette colours
  stay legible on models with many wall types; selecting a legend colour or a grid row no longer
  yanks you out to the 3D view; and the filter dropdowns no longer clip long names.
- **Warnings Breakdown**: selecting several rows now selects them all in the model. A single dead
  element in the snapshot used to kill the entire selection.
- **Check + Upgrade Model Version**: finished rows are readable in the light theme again; Done
  and Failed rows painted as near-black bands that swallowed the destination filename.
- **F1**: pressing it used to open the B45 page *and* Autodesk's Revit help on top of it.
- **Multi-monitor**: notifications, update prompts, announcements and the ribbon dropdowns now
  appear on the monitor running Revit instead of always the primary display, and land correctly on
  desktops that mix display scaling.
- **Light theme**: selected rows washed out in Clash Map, Copy Project Parameters and Create
  Sheets, and several Parameter Control labels were pale blue on white.
- **Dropdowns**: long lists no longer cut off their last item.

### Performance
- **Revit startup**: the usage database no longer initialises on Revit's startup path. It was
  measured at 155-930 ms, between 65% and 88% of the add-in's entire startup cost, and nothing on
  startup needed it.
- **Opening Revit or a model** no longer runs a full census of every element and link in the
  document. It was collected twice per open and never used.
- **Model Size**: repeat Deep Scans are served from the model cache and finish in seconds.

### Security
- Updated the bundled Microsoft runtime libraries to their latest secure versions, following the
  Autodesk App Store security review.

### Platform
- Full support: Revit 2023, 2024, 2025, 2026, and 2027.

## [2.0.3] – 2026-07-20

> A new Model Size tool, a refined interface across the whole suite, and rock-solid
> Copy & Place Detail Sheets on large models.

### Added
- **Model Size**: a new tool that pinpoints what's inflating your model's file size and
  lets you delete unused families in one click, built into a refreshed Check Model Health.

### Changed
- **Interface refresh**: cleaner, more consistent buttons and dialogs across the whole
  suite, tuned for both dark and light themes.
- **Check Spaces**: now modeless: keep working in Revit while the window is open.
- **Create Sheets**: a resizable Target Models panel and a cleaner layout.
- **Place on Existing Sheet**: click anywhere on a preview header to collapse it (not just
  the arrow), plus layout refinements.
- **Parameter Control**: the category picker is now resizable, with a clearer list and a
  "Show only selected" toggle.
- **Sheet Navigator**: smoother fade-in, and it remembers its last position.

### Fixed
- **Copy & Place Detail Sheets**: reliable on large models now: progressive commit, better
  view-tab handling, and no freeze when placing viewports.
- **Light theme**: hard-to-read text and near-invisible button borders fixed across many
  windows (including the Resize Clash Spheres value field).
- **Clear View (Preserve Links)**: correctly restores each link's visibility state.
- **Check Parameters**: the Summary table can be resized by its bottom grip again.
- **Find**: the Find / Previous / Next buttons no longer clip at the window edge.
- **Check Coordinates**: the "unconfigured coordinates" notice no longer needs a scrollbar.

### Platform
- Full support: Revit 2023, 2024, 2025, 2026, and 2027.

---

## [2.0.2] – 2026-07-12

> A polish-and-performance release: an Apple-style toast system that replaces interrupting dialogs, a
> light-theme selection you can actually read, faster startup, and a wave of QA/QC refinements from
> the field.

### Added
- **Apple-style notifications**: routine, non-blocking messages now surface as clean floating toasts
  in the corner of Revit, with a subtle slide-in and auto-dismiss, instead of interrupting your work
  with a dialog.

### Changed
- **Light-theme selection, redesigned**: selected rows now use a clear accent-blue highlight with
  white text, replacing the washed-out look that made values hard to read. Applied consistently across
  ~35 windows, including View, Element, and Warnings Breakdown and Check Parameters results.
- **Parameter Control, rename without losing data**: renaming a parameter now preserves its values
  (including on grouped elements) and keeps it working in schedules and filters. The Rename / Replace
  dialog and its selection now follow your theme correctly.
- **Check Parameters**: Refresh a single tab or everything, an opt-in Select-in-model, Ctrl+Enter
  fill-down, and an in-window Excel import with a simpler, corrected import preview.
- **Check Walls**: grid combo and numeric cells are now fully editable.
- **Faster startup**: the update check no longer blocks the splash path, so Revit reaches a usable
  state sooner, and the critical-update lock is now airtight.
- **Settings, reorganized**: the Visible Modules launcher moved to the end of the Revit Settings panel
  and now reads "Settings," and the plug-in launcher is a clearer two-line "Plug-in / Settings."
- **Window polish**: standardized 32×32 chrome buttons and a unified 1px accent divider across the
  sheet-command windows.

### Fixed
- Light theme: dark text on blue accent buttons (Check Model Health), invisible secondary-button hover
  text (14 windows), and an invisible toast close button (4 toasts).
- The selection checkbox now stays visible on selected rows.
- Corrected stale PayPal references, donations are handled through Stripe.

### Platform
- Full support: Revit 2023, 2024, 2025, 2026, and 2027.

---

## [2.0.1] – 2026-07-10

> A hotfix release polishing the 2.0.0 launch.

### Fixed
- Fixed a Revit crash when editing combo cells in Check Walls.
- Light theme, stronger input and combo borders so controls no longer read as washed out.
- More reliable light/dark theme and language sync across products.
- Installer, self-heal of the legacy add-in manifest, fixing a duplicate add-in ID load error.
- Plugin Info, cleaner version display, plus general stability fixes.

### Platform
- Full support: Revit 2023, 2024, 2025, 2026, and 2027.

---

## [2.0.0] – 2026-07-08

> **B45 Labs is now B45 Labs · Coordination**: and this is the biggest release we've ever shipped.
> A ground-up visual redesign that follows your Revit theme, the whole suite in five languages, a
> wave of new QA/QC tools, a reimagined Create Sheets, and a privacy-first data model. This is the
> release that turns B45 Labs from a toolset into a coordination platform.

This version also marks the start of the **B45 Labs product line**: **Library** (Content Browser,
Family Manager, Detail Library) now ships as its own product, and **Connect**: the in-Revit
assistant, is on the way.

### Added
- **Check Spaces**: a new MEP QA/QC tool for spaces: review Number, Name, Level, offsets, Area, and
  Volume alongside HVAC Zone, Space Type, Occupants, and Design-vs-Calculated heating and cooling
  loads, side by side.
- **Check Areas**: a new modeless editor for areas: edit Number and Name, filter by Area Scheme, see
  Perimeter, and catch Placed / Not Placed / Not Enclosed problems at a glance.
- **Check Annotations**: a new tag-coverage auditor: finds Untagged, Wrong-tag, Empty-tag, Orphan-tag,
  and Duplicate-mark/tag issues across taggable categories, with Active view / All views / Selected
  sheets scopes, an in-model QA status you can approve or ignore (saved with the model), graphic
  highlighting, and reusable presets.
- **Check Monitored Elements**: a new QA/QC command to paint, isolate, and select monitored elements.
- **Sheet & View Navigator**: a new modeless palette to step Previous / Next / Parent Sheet in Project
  Browser order, jump to any sheet, and navigate with Page Up / Page Down on the canvas.
- **Import Parameters from Excel**: a new command that round-trips with Check Parameters: edit in a
  spreadsheet, preview grouped by element, and write values back.
- **Change Language**: a new unified language picker for both the plug-in and Revit, with the ribbon
  updating live (no restart for plug-in-only changes).
- **Multi-language interface**: the plug-in is now available in **English, Português (BR), Español,
  Français, and Русский**. *(The four non-English languages ship as **BETA**: AI-assisted drafts
  pending native review. Tell us where the wording can be better: support@b45labs.com.)*
- **Live theme system**: a two-mode theme (fixed or Follow-Revit) where every window re-tints in real
  time when you switch Revit's light/dark UI. Pick your mode in the Modules dialog.
- **Personalize B45**: a value-first "Personalize B45" panel and a greeting that welcomes you by name
  across the plug-in. Your profile is stored on your PC only and never shared.
- **Broadcast announcements**: an opt-in, signed startup message channel so you hear about new releases
  and news without leaving Revit.
- **Export my data / Erase my data**: full data portability: export everything B45 holds for your
  install, or erase it locally and on our servers, on request.

### Changed
- **Create Sheets, reimagined**: now modeless, builds one sheet list across multiple open models,
  supports Print Sets, sheet-parameter columns, number prefixes/suffixes, "update existing by number,"
  a progress bar, and a redesigned Excel template with date import.
- **Copy to Sheet, Copy Entire Sheet & Place on Existing Sheet, completely revised**: the cross-sheet
  and cross-model documentation workflow was reworked and improved, choose exactly what comes along
  (title blocks, sheet annotations) with tri-state "select all" headers, plus stability and UX polish.
- **Check Parameters, inline editing**: edit instance and type parameter values right in the grid and
  write them back, with locked cells dimmed and empty cells flagged.
- **Warnings Breakdown**: a three-level hierarchy with 3D isolate/highlight, Model vs Documentation
  grouping, refresh, an opt-in "select in model" toggle, and CSV/XLSX export.
- **Import Table by Key**: now imports spreadsheets that don't have an Element ID column.
- **Clear View**: smarter, safer link handling, including a fail-safe "With All Links" mode.
- **Check Rooms**: a scope selector, immediate modeless Apply, and a Name column that no longer repeats
  the room number.
- **"Select in model" is now opt-in** on tools that follow your row selection, browsing a results list
  no longer changes your model selection unless you turn it on.
- **Update notifications are now tiered**: a gentle toast for routine updates, a modal only when it
  matters, replacing the old always-blocking prompt.
- **Visible Modules**: refined, with whole-panel show/hide toggles and correct anchored positioning;
  it's also where you pick the theme mode (fixed or Follow-Revit).
- **Plugin Info (About), refreshed**: it now lists each installed product's version, follows your Revit
  theme, and lets you opt in to product-news email updates.
- **Ribbon refresh**: a cleaner "Coordination" tab, reorganized panels, icon-only stacked commands, and
  a Help panel that's always visible.
- **Visual consistency pass**: a unified dark dropdown and checkbox everywhere, a reworked scrollbar
  across ~47 windows, consistent 32-px grid rows across the Check family, and a full light-theme
  legibility sweep.
- **Ribbon icons, full redraw**: the entire icon set was reworked from the ground up, crisp light/dark
  glyphs at multiple resolutions (one `.ico` per command with a legacy fallback), with missing and
  mismatched icons reconciled so every command reads as one coherent set across the suite.

### Fixed
- Fixed a crash on Revit shutdown when copying/placing sheets.
- Fixed a freeze-then-crash when changing theme or canvas color.
- Check Coordinates PDF export now works reliably.
- Create Sheets can import an Excel file while the workbook is open.
- Check Model Health reads correctly in non-English Revit and no longer aborts on stale references.
- Correct default 3D view is used in workshared models (Clash Map, Clear Painted).
- Warnings 3D isolate now applies visually.
- Fixed several minor display glitches (stray glyphs in undo names, selection colors).

### Security & Privacy
- **Consent-based, opt-out telemetry**, with your local profile now encrypted at rest (DPAPI) and a path
  sanitizer that strips file paths from diagnostics.
- **Data minimization**: B45 no longer collects operating-system or hardware environment data.
- **Right to erasure**: erase your data locally and request server-side deletion, independent of the
  telemetry setting.
- Hardened the auto-update supply chain: signed manifests with replay protection, and the API secret
  removed from source (injected at build time).
- Foreign add-in crashes are filtered out of our diagnostics, we only log B45's own errors.
- Updated bundled libraries to clear a known security advisory (OpenMcdf → 3.1.4).

### Under the Hood
- Large-model performance: single-pass collectors replace slow O(n²) scans in Check Model Health and
  parameter checking; per-clash isolation in Clash Map.
- Stability: read-only-document guards on every write command, hardened background-event handlers to
  prevent modeless-window crashes, and a sanitizer so raw error text never reaches you.
- Localization infrastructure and Revit-language detection powering the new multi-language UI.
- Full Revit 2027 (.NET 10) compatibility, including database interop and the Check Spaces zone API.

### Just for fun
- 🎮 A couple of easter eggs are hiding in **About Me** to brighten the workday, unlocked by a certain
  legendary button sequence any retro gamer knows by heart. Happy hunting.

### Notes
- Full support: **Revit 2023, 2024, 2025, 2026, and 2027**.
- The four non-English languages ship as **BETA** (AI-assisted drafts). If a translation reads wrong,
  email support@b45labs.com with the command name, the current text, and your suggested wording.
- Feedback and bug reports: [support@b45labs.com](mailto:support@b45labs.com)

---

## [1.2.0] – 2026-05-06

> Content Browser launches, Warnings Breakdown joins Check Model Health,
> a brand-new cross-sheet workflow, and Revit 2027 is now fully supported.

### Added
- **Content Browser**: a new dockable pane to browse, preview, and load
  content directly into the active model. Two sections (your active model
  and your external libraries), each with sub-tabs for:
  - **Families** (loadable `.rfa` from disk and from any open document)
  - **System types** (Walls, Floors, Ceilings, Roofs, Pipes, Ducts, and
    more, apply to selection or import to the active model)
  - **Materials**
  - **Patterns** (drafting and model fill patterns)
  - **Drafting Views** (single-click activate, double-click cross-doc
    insert with auto-rename)

  Includes global search, Favorites and Recents (universal across tabs),
  filter modes (All/Favorites/Recents), thumbnail previews, multiple
  layout/size options, and adaptive layout for narrow dock widths.
- **Place on Existing Sheet**: a new command under *Import from Model*.
  Pick a source model, choose a sheet, pick the views/elements you want,
  and place them on a target sheet in the current model, same position
  or centered, with the source title block brought along.
- **Warnings Breakdown**: Check Model Health now opens a dedicated
  Warnings window with filters, statistics, expandable rows, element-ID
  copy-to-clipboard, and CSV export.
- **Visible Modules**: a new dropdown to show or hide ribbon buttons
  individually (13 modules covered). Changes apply on the fly without
  restarting Revit; a plugin update automatically restores hidden
  buttons so newly added features are discoverable.

### Changed
- **Check Model Health**: threshold colors on the main panel, the
  Warnings card is now a single-click entry into the new Warnings
  Breakdown window, and the rest of the screen gets out of the way
  while you drill in.
- **Model Progress Analyzer**: snapshot timestamps now display in your
  local time (previously UTC), with the offset prefixed (e.g.
  `UTC-04:00`) so the date never feels ambiguous. Comparison view also
  refined for clearer side-by-side reading.
- **Documentation panel**: *Copy Detail Sheets* received a visual
  refresh and a sheet-number fix; *Copy to Sheet* commands consolidated
  into a single, cleaner workflow; *Import from Model* UX cleaned up to
  match the rest of the panel.
- **Upgrade Model Version**: new Settings dialog with per-extension
  destinations and a polished file-source picker; `.rte` templates now
  upgrade through the correct project-document fallback.
- **Sync Sheet Issue Date**: replaced the native message boxes with the
  branded B45 dialog for visual consistency.
- **Localization (groundwork)**: broad refactor that replaces
  name-based Revit lookups with language-independent IDs throughout the
  add-in. Combined with new shared terminology, this is the foundation
  for full multi-language UI support, Portuguese (pt-BR) already
  rendering correctly behind the scenes; the official multi-language
  release lands in the next version.
- **Window centering**: every command window now centers consistently
  over the Revit window, including on multi-monitor setups. The branded
  *InfoDialog* uses the same logic.
- **Stability pass**: across the full add-in: ribbon icon refresh on
  theme change, multi-monitor positioning fixes (Find / Find &
  Replace / Check Spelling), and a long tail of polish across commands.

### Fixed
- **Resize Clash Spheres**: scope-combo regression introduced in v1.1.0
  is resolved.
- **Check Spelling**: v1.1.0 regression resolved; window now opens and
  centers correctly on every monitor configuration.

### Security
- **PdfSharp 6.2.4**: replaced the previous PDF library to drop the
  ImageSharp CVE chain entirely. No paid-license dependency.
- **Update Gate**: HTTPS host allowlist on download URLs and signature
  verification scaffolding for auto-updates.
- **OpenMcdf 2.4.1**: combined with a new RFA input guard, neutralizes
  the GHSA-jxpf-xq2m-q525 advisory at the parser entry point.
- **Telemetry**: error messages are now PII-sanitized before being
  written to the local log. The unobserved-task exception handler now
  ignores exceptions thrown entirely by other Revit add-ins running in
  the same process, eliminating the bulk of cross-add-in noise from the
  error pipeline.

### Notes
- Full support: **Revit 2023, 2024, 2025, 2026, and 2027** (Revit 2027
  promoted from Beta to full support).
- Multi-language UI (Portuguese first, more to follow) ships in the
  next release, the v1.2.0 work is the groundwork that makes it
  possible.
- Feedback and bug reports: [support@b45labs.com](mailto:support@b45labs.com)

---

## [1.1.0] – 2026-05-01

> Check Spelling, Find & Replace, major command rebuilds, and a full platform upgrade.

### Added
- **New Commands (3)**
  - **Check Spelling**: detects spelling errors across text parameters in the model,
    with offline dictionary support (en-US, pt-BR, es-ES) and a custom BIM vocabulary
    filter. Project dictionary supports Export/Import.
  - **Find & Replace**: batch find and replace text across parameters and elements
    throughout the model in a single non-modal operation.
  - **Find**: quick single-term search across model text parameters.
- **Website**: full documentation hub accessible directly from the ribbon. Includes
  command-by-command explanations, short video tutorials, step-by-step guides,
  screenshots, and a user roadmap where users can request features, track
  development, and report issues.
- **Stripe**: support/donation platform upgraded to Stripe for a smoother,
  more reliable experience.
- **Platform, Revit 2027 (Beta)**: experimental support for Revit 2027 via
  `net10.0-windows` build configuration.

### Changed
- **Copy Detail Sheets**: fully rebuilt engine and UX. Faster, more reliable,
  and significantly smoother to use.
- **Create Sheets**: rebuilt from the ground up with a more fluid UX and
  improved error handling throughout.
- **Check Levels, Check Walls, Check Rooms**: UX improvements and expanded
  usage data collection for better analytics.
- **Check Coordinates**: graphical and UX improvements.
- **Parameter Control**: UX refinements.
- **User Profile**: Complete window redesign. New two-column layout with avatar
  card and profile-completion progress. Added *Experience with Revit* selector and
  multi-select discovery tags (with free-text detail for *Other* and
  *Conference / talk*). Legacy saved profiles are migrated automatically.
  Ribbon button label updated to *User Profile*.
- **Sync Sheet Issue Date**: UX improvements.
- **Move Views, Copy View to Sheet, Copy Legends, Copy Schedules**: stability
  improvements across the Documentation panel commands.
- **Documentation panel availability**: *Copy Legends* and *Copy Schedules*
  now require an active sheet (were always enabled); *Create Sheets* and
  *Sync Sheet Issue Date* are now always enabled (previously required an
  active sheet). Behavior now matches what each command actually needs.
- **Check Model Version / Upgrade Model Version**: now accessible without
  an open model.
- **Security**: security improvements across all commands and data collection
  paths; usage and performance telemetry refined and validated.

### Fixed
- PDF, Excel, and other export operations, stability and output corrections.

### Notes
- Full support: **Revit 2023, 2024, 2025, and 2026**.
- Beta support: **Revit 2027**.
- Feedback and bug reports: [support@b45labs.com](mailto:support@b45labs.com)

---

## [1.0.4] – 2026-04-06

> The biggest update yet, 4 new features, a smarter parameter workflow,
> and a full stability pass across the entire add-in.

### Added
- **New Commands (4)**
  - **Parameter Control**: the most requested feature is here. Create, manage, and
    export shared and project parameters without ever leaving Revit. Batch-create
    parameters across multiple categories and groups, inspect everything bound to
    your model, and export to a Revit-ready `.txt` or Excel file in one click.
  - **Model Progress Analyzer**: track your model's evolution over time. Capture
    snapshots of 14+ key metrics and compare them as the project develops. Snapshots
    travel with your `.rvt` file, no external database, no extra steps.
  - **My Profile**: personalize your B45 Labs experience. Set your name, company,
    role, and industry. Your preferred name appears in your greeting every time you
    open the add-in.
  - **Website Button**: quick access to the B45 Labs website directly from the
    ribbon. Release notes, documentation, and roadmap always one click away.

### Changed
- **Check Levels**: more reliable, with improved error handling and edge case coverage.
- **Check Walls**: batch processing stability improvements.
- **Check Parameters**: broader parameter coverage and cleaner error reporting.
- **Code Quality**: general stability pass across all existing commands.
- **Security**: full audit completed. No sensitive data is collected, stored,
  or transmitted.

### Fixed
- **Telemetry**: resolved stability issues in the background data pipeline,
  including session tracking and thread-safety fixes.

### Notes
- Compatible with **Revit 2023, 2024, 2025, and 2026**.
- Feedback and bug reports: [support@b45labs.com](mailto:support@b45labs.com)

---

## [1.0.3] – 2026-03-18 *(Beta)*

### Added

- **New Commands (6)**
  - Check Levels, validates level naming, elevation consistency, and ordering.
  - Check Walls, audits wall types, constraints, and structural parameters.
  - Check Rooms, checks room naming, area, and placement validity.
  - Sync Sheet Issue Date, batch-updates the issue date parameter across sheets.
  - Check Model Version, inspects and reports the Revit version of external files.
  - Upgrade Model Version, batch-upgrades external files to the current Revit version.

- **User Profile**
  - New *My Profile* tab in the About window.
  - Fields: Full Name, Preferred Name, Email, Company, Role, Industry, Sector, How you found us.
  - Preferred Name is used for avatar initials and the greeting message.
  - Profile is saved locally (`%AppData%\B45Labs\user-profile.json`) and synced to Bubble in the background.

- **Platform, Revit 2023 and 2024**
  - Expanded support from Revit 2025/2026 to all four versions: 2023, 2024, 2025, 2026.
  - Unified build system (R23/R24 via `net48` legacy project; R25/R26 via `net8.0-windows`).

### Changed

- **UI, Complete Redesign**
  - All command windows and dialogs rebuilt with the new Autodesk-style visual language.
  - Unified dark theme: consistent colors, spacing, typography, and corner radii throughout.
  - Autodesk brand blue (`#0696D7`) replaces the previous accent (`#2E7CF6`) across all surfaces.
  - Blue divider accent line below every title bar, consistent across all windows.
  - Flat button style (no drop shadows), uniform input field height (`34px`), and tighter spacing.
  - Icons, status bars, toolbar buttons, and DataGrid row styles aligned to the new design system.

- **Code Quality**
  - General stability improvements and internal refactors aligned with B45 coding standards.
  - Improved error handling and best-effort patterns across all commands.
  - `ElementId.Value` used consistently throughout (removed all `.IntegerValue` usages for R25/R26 compatibility).

- **Security**
  - Full security review pass on all commands and telemetry paths.
  - Confirmed: no sensitive data is collected, stored, or transmitted.

### Notes
- This is a **beta release**. Installer distributed as `B45Labs_Installer_v1.0.3_Beta`.
- Compatible with **Revit 2023, 2024, 2025, and 2026**.
- Feedback and bug reports: [support@B45Labs.com](mailto:support@B45Labs.com)

---

## [1.0.2] – 2026-03-01

### Added
- **Documentation Tab (6 new commands)**
  - Move Views
  - Duplicate Views
  - Copy Legends
  - Copy Schedules
  - Create Multiple Sheets
  - Copy Sheet From Another Model
- **UI / About**
  - Updated the About Me content and added an optional donation button.

### Changed
- **UI & Experience**
  - Improved UI consistency across dialogs, icons, and output messages.
  - Rebuilt the About Me experience (layout, content, and behavior).
- **Core Tools**
  - Refactored Check Coordinates for higher reliability and maintainability.
- **Telemetry & Insights**
  - Upgraded usage/error tracking to better understand command distribution and error patterns.
  - Improved mapping consistency for higher reporting quality.
- **Security & Privacy**
  - Completed a code + telemetry security review (no sensitive data is collected).
- **Stability & Maintainability**
  - General stability improvements and internal refactors aligned with B45 coding standards.

### Fixed
- Fixed YouTube link (PT-BR tutorials recorded and currently being published; EN tutorials coming soon).
- Fixed installer issues that could cause installation failures.

### Distribution
- Implemented digital signing for trusted distribution.

---

## [1.0.1] – 2026-01-27

### Changed
- **Legal / Compliance**
  - Updated Terms of Use (EULA) to clarify that B45 Labs is not a technical authority and that all outputs must be independently validated by the user.
  - Updated Privacy Policy wording to clarify telemetry motivations, limitations, and that no sensitive personal data is intentionally collected.
- **Documentation**
  - Updated README telemetry/diagnostics description and references to PRIVACY.md and TERMS.md.
  - Updated SECURITY and SUPPORT references for consistency.

---

## [1.0.0] – 2026-01-01

### Improved
- **Rebrand (BIM Genie → B45 Labs)**
  - Updated naming across UI, ribbon tabs, commands, and documentation.
  - Plugin identity surfaces aligned with the new B45 Labs brand (labels, dialogs, and messaging).
- **Platform & Architecture**
  - Internal refactor to improve stability, maintainability, and long-term scalability.
  - Cleaner separation between UI, core services, and Revit API logic.
- **User Experience**
  - More consistent dialogs, icons, and output formatting across tools.
  - Improved clarity of execution messaging and results for QA/QC review workflows.
- **Reliability & Diagnostics**
  - Best-effort behavior expanded: isolated failures are less likely to break entire operations.
  - Logging and error handling refined for more stable sessions and easier troubleshooting.

### Added
- **New Commands / Toolset Expansion**
  - New commands introduced as part of the ongoing B45 Labs roadmap.
  - Feature coverage expanded across existing tool categories.
- **Compatibility**
  - Added support and validation for Revit 2026 (while maintaining Revit 2025 compatibility).

### Notes
- First stable release, focused on rebranding and platform stabilization.
- Compatible with **Revit 2025** and **Revit 2026**.

---

## [0.0.11-beta] – 2025-08-30

### Improved
- **Get Element Coordinates**
  - Rewritten for higher precision using cross-reference with Spot Elevation.
  - Now automatically detects Survey Point clip status (clipped/unclipped).
  - Fixed X/Y value inversion in specific project contexts.
  - Results are now formatted for better readability (X, Y, Z in clear columns).
  - Organized presentation: Survey Point → Base Point → Internal Origin.
- **Check Coordinates**
  - Now powered by the new `Get Element Coordinates` engine with full precision.
  - Added detection of misalignment between Survey and Base Points.
  - Output messages are clearer and more consistent, with feedback on detected issues.
  - Logic simplified for easier maintenance.
- **Check Model Health**
  - New command: **Links & Imports Breakdown** – analyzes linked RVT and CAD files.
  - Performance optimized in data collection using `FilteredElementCollector`.
  - Better segmentation of internal checks by theme (Overview, Views, Elements, Links...).
  - Outputs are now more user-friendly for reading and auditing.

### Fixed
- Fixed bug where coordinates were mirrored in some models.
- Visual and rotation adjustments to icons in the "Model Check" tab.
- Fixed bug affecting models with multiple active survey points.

### Notes
- Beta release, compatible with **Revit 2025** only.

---

## [0.0.10-beta] – 2025-07-23

### Added
- Move Views, Toggle Reference Points, Clear View With/Without Links, Reset Chat.
- New icons for all tools, including light/dark variants.
- New command groups in the Ribbon.

### Changed
- Full Ribbon redesign with commands grouped by category.
- Improved dark/light theme detection with dynamic icon switching.

### Fixed
- Command routing inconsistencies due to refactoring.
- Tooltip duplication and icon flickering in light mode.
- Issue where painted elements were not being correctly reset.

### Notes
- Beta release, compatible with **Revit 2025** only.

---

## [0.0.9-beta] – 2025-06-05

### Changed
- Reorganized ribbon commands across appropriate categories.
- Standardized internal command naming for consistency across UI, Assistant, and tracking.

### Fixed
- Button order inconsistencies, tooltip mismatches, and internal mapping issues.

---

## [0.0.8-beta] – 2025-05-30

### Added
- Check Model Health, Check Parameters, Check Painted Elements.
- Export/Import Worksets, Select All In-Place Elements, Clear/Reset Painted Elements.
- External Tools tab (Check Model Version, Upgrade Model Version).
- Change Language, Plug-in Info, YouTube Tutorials.

### Changed
- NWC View, Clash Map, Clear View Preserve Links enhanced.
- Ribbon restructured into consistent user-friendly groups.
- B45 Labs Assistant: dark/light mode, Enter key, Clear Chat button.

### Fixed
- Duplicate `.addin` file creation, JSON serialization issues, visual layout in light theme.

---

## [0.0.7-beta] – 2025-04-12

### Changed
- Clear View command now supports views with View Templates.

### Fixed
- Scroll behavior issue in the B45 Labs Assistant panel.

---

## [0.0.6-beta] – 2025-04-03

### Added
- Analytics: continent, country, city, screen resolution.
- Geolocation API integration.

### Changed
- Assistant personality refined; improved UI/UX interactions.

---

## [0.0.5-beta] – 2025-04-02

### Added
- Bubble sync fully operational.
- "Clear Conversation" button in Assistant.

### Changed
- Clash Map performance improved; Clear View refined.

---

## [0.0.4-beta] – 2025-03-25

### Changed
- Stability, memory, and error handling improvements.
- Unified focus on Revit 2025+ API.

---

## [0.0.3-beta] – 2025-03-23

### Changed
- SQLite database path updated to `C:\ProgramData\B45Labs`.
- Improved version check system and update prompt UX.

---

## [0.0.2-beta] – 2025-03-21

### Changed
- Plugin metadata and text refinements for public testing.

---

## [0.0.1-beta] – 2025-02-20

### Added
- Initial release: core activity tracking, command usage logging, error reporting.
- Local SQLite database and background Bubble sync structure.
