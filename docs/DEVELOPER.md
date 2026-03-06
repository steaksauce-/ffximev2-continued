# FFXI ME! v2 — Developer Documentation

This document describes the architecture, file formats, and key components of the FFXI ME! v2 codebase for maintainers and contributors. The project is a fork maintained by **Shyko (Odin)** / **steaksauce** (2025+); original by Yekyaa (Chris Baggett), 2005–2014.

---

## Table of contents

1. [Solution structure](#1-solution-structure)
2. [Architecture overview](#2-architecture-overview)
3. [Project: FFXI_ME (main application)](#3-project-ffxi_me-main-application)
4. [Project: Yekyaa.FFXIEncoding](#4-project-yekyaaffxiencoding)
5. [File formats](#5-file-formats)
6. [FFXI DAT loading and Auto-Translate](#6-ffxi-dat-loading-and-auto-translate)
7. [Settings and preferences](#7-settings-and-preferences)
8. [Build and maintenance](#8-build-and-maintenance)
9. [Known compatibility fixes](#9-known-compatibility-fixes)

---

## 1. Solution structure

```
ffximev2-master/
├── README.md
├── docs/
│   └── DEVELOPER.md          (this file)
└── FFXI_ME_v2/
    ├── FFXI_ME_v2.sln        (Visual Studio 2010 format; opens in any recent VS)
    ├── FFXI_ME/              (main WinForms application)
    │   ├── FFXI_ME_v2.csproj
    │   ├── FFXI_ME_v2_Program.cs   (entry point, command-line parsing)
    │   ├── FFXI_MEMainForm.cs      (main window, tree, editor UI)
    │   ├── FFXI_MEMainForm.Designer.cs
    │   ├── FFXI_MEMacroFileMethods.cs  (CBook, CMacro, CMacroFile, load/save)
    │   ├── Utilities.cs             (Preferences, Settings, path helpers)
    │   ├── OptionsDialog.cs
    │   ├── SearchForPhrase.cs
    │   ├── AboutBoxForm.cs, CreditsDialog.cs, etc.
    │   └── Properties/
    └── Yekyaa.FFXIEncoding/  (encoding + AT phrase loading library)
        ├── Yekyaa.FFXIEncoding.csproj
        ├── Yekyaa.FFXIEncoding.Class.cs   (FFXIEncoding: UTF-16 ↔ FFXI bytes)
        ├── ATPhraseLoader.cs              (load DATs, build AT phrase lists)
        ├── SplashScreen.cs
        └── Properties/
```

- **Target framework:** .NET 2.0 (both projects).
- **Output:** `FFXI_ME_v2.exe` (main app) and `Yekyaa.FFXIEncoding.dll` (referenced by the main app). Post-build copies place the EXE in the solution directory.

---

## 2. Architecture overview

- **FFXI_ME** is a Windows Forms app. It discovers and opens FFXI USER directories, builds a tree of characters/books/macro files, and provides the macro editor UI (lines, names, buttons, TAB completion, context menus).
- **Yekyaa.FFXIEncoding** is a class library used by FFXI_ME for:
  - **FFXIEncoding:** Convert between UTF-16 (editor) and the game’s custom byte encoding (macro file bytes).
  - **FFXIATPhraseLoader:** Locate the FFXI install (registry), resolve DAT paths via VTABLE/FTABLE, load items/key items/jobs/areas/abilities/spells/AT phrases from game DATs, and expose `GetPhrases()` / `GetPhraseByID()` for the UI.

Data flow (simplified):

1. **Startup:** `MainForm_Load` → create `FFXIATPhraseLoader` (language, load flags) → loader uses registry path + VTABLE/FTABLE to find DATs and fills phrase arrays.
2. **Open folder/file:** User selects a path → app recurses for `mcr*.dat` and book files → builds `CBook` / `CMacroFile` list and tree.
3. **Open macro file:** `CMacroFile.Load()` reads binary macro file (see [Macro file format](#macro-file-dat-format)) → decodes lines/names with `FFXIEncoding` and optional AT phrase expansion → fills `CMacro` array (20 macros × 6 lines + name).
4. **Edit / TAB:** User edits text; TAB triggers search over `ATPhraseLoader.GetPhrases()` and inserts `<...|...>` AT tokens.
5. **Save:** `CMacroFile.Save()` builds 7600-byte data block, computes MD5, writes header + hash + data (7624 bytes total).

---

## 3. Project: FFXI_ME (main application)

### Entry point

- **FFXI_ME_v2_Program.Main** (STAThread):
  - Parses command line: `/admin=...`, `/debug`, `/options` / `-o`, and path arguments (passed to `Preferences.AddLocation` / `PathToOpen`).
  - Enforces single instance via a named Mutex.
  - Creates and runs `MainForm`.

### Main form (FFXI_MEMainForm)

- **Responsibilities:** Tree view (characters/books/macro files), macro editor (20 buttons, 6 lines + name per macro), menus, dialogs, drag/drop, TAB completion, context menus for AT and special characters.
- **Key fields:**
  - `_ATPhraseLoader` — single loader instance created in `MainForm_Load`.
  - `MacroFiles`, `BookList`, `characterList` — in-memory model of opened books and macro files.
  - `settings` — persisted options (see [Settings](#7-settings-and-preferences)).
- **Events:** Load (create AT loader, build background menus), folder open, file open, selection change, save, etc.

### Macro and book model (FFXI_MEMacroFileMethods.cs)

- **CBook:** One “book” (macro set). Holds book names array, filename, changed/deleted state. Load/Save use a binary format: 8-byte header + 16-byte MD5 + 320 bytes of book names (16 bytes × 20).
- **CMacro:** One macro (Ctrl-1 … Alt-0). `Name` (display), `Line[0..5]` (six command lines), `MacroNumber` (0–19), optional `TreeNode` reference.
- **CMacroFile:** One macro file (e.g. `mcr1.dat`). Contains:
  - Version (UInt32), MD5 digest (16 bytes), 20 × CMacro data (see [Macro file format](#macro-file-dat-format)).
  - References to `FFXIATPhraseLoader` and `FFXIEncoding` for decode/encode and AT phrase resolution on load.
  - Load/Save implemented in `Load(string fileName, FFXIATPhraseLoader loaderReference)` and `Save(string fileName)`.

### Utilities and preferences

- **Utilities.cs:**
  - **Preferences:** Static app-wide settings (paths, language, LoadItems/LoadKeyItems/LoadAutoTranslatePhrases, UI options, colors, etc.). Not all persisted; some are runtime-only.
  - **Settings:** XML-backed key/value store (`GetSetting`/`PutSetting`) for persisted options; file at `Documents\FFXI ME!\settings.xml`.
  - Path helpers (e.g. `AddLocation`, `EllipsifyPath`), and logic to normalize “paths to open” (files vs folders).
- **LogMessage:** Writes to `Documents\FFXI ME!\Logs\` when debug/logging is enabled.

---

## 4. Project: Yekyaa.FFXIEncoding

### FFXIEncoding (Yekyaa.FFXIEncoding.Class.cs)

- Custom `System.Text.Encoding` subclass for FFXI’s character set.
- Uses embedded resources `encoding.bin` and `decoding.bin` (mapping tables) for UTF-16 ↔ game bytes.
- **Markers:** `StartMarker` `'\uFF1C'` (`<`), `MiddleMarker` `'\uFF5C'` (`|`), `EndMarker` `'\uFF1E'` (`>`) for Auto-Translate tokens in editor text.
- Main API: `GetBytes(string)`, `GetString(byte[])`, plus `GetByteCount`/`GetCharCount` overloads.

### FFXIATPhraseLoader (ATPhraseLoader.cs)

- **Role:** Resolve DAT paths from the FFXI install directory and VTABLE/FTABLE, then load:
  - Items (GIL, ARMR, WPNS, PUPP, OBJS, ITEMS) from item DATs.
  - Key items, jobs, areas, abilities, spells, and Auto-Translate phrase list from their respective DATs.
- **Registry:** `GetRegistryKey()` checks `HKLM\SOFTWARE\PlayOnline…\InstallFolder` and `Wow6432Node` variants for the FFXI install path.
- **File resolution:** `LoadFileIDs(string path)` uses `VTABLE.DAT` and `FTABLE.DAT` under that path to map logical file numbers to actual filenames; results stored in `_fileNumberArrayList`. The loader also has a fixed `_fileNumberArray` of indices for known types (items, jobs, area, abil, spel, key, AT_P) per language (JP, EN, DE, FR).
- **Data structures:**
  - **FFXIATPhrase:** One phrase (StringResource, Language, GroupID, MessageID, value, shortvalue, BaseType, Type, Flags). Used for items, key items, jobs, areas, abilities, spells, and AT phrases.
  - **itemFormat / itemHeaderFormat:** Parsed from item DAT blocks (decode + binary layout). Item types have different skip offsets (e.g. weapons 34 bytes, armor 26, etc.).
- **Decoding:** Item DAT blocks are 0x200 bytes per chunk; `DecodeBlock(bytes, 5)` applies bit-rotate-right by 5 to each byte. Then the first 0x200 bytes of the decoded block are parsed as one item record (header + type-specific skip + string count + string entries).
- **Public API:** `GetPhrases(...)` (many overloads by string resource, language, group, message ID, search string), `GetPhraseByID(byte, byte, byte, byte)`, `FFXIConvert` (FFXIEncoding), `fileNumberArrayList`.

### SplashScreen

- Shown during AT phrase loading; progress and status messages.

---

## 5. File formats

### Macro file (`.dat` — e.g. `mcr1.dat`)

- **Total size:** 7624 bytes (0x1DC8). Validated by `IsMacroFile(FileInfo)` (length must be 0x1DC8).
- **Layout:**
  - **Header:** 4 bytes version (must be 1), 4 bytes reserved, 16 bytes MD5 digest.
  - **Data block:** 7600 bytes = 20 macros × 380 bytes each:
    - 4 bytes filler
    - 6 × 61 bytes per line (null-padded; line text in FFXI encoding)
    - 9 bytes macro name (null-padded)
    - 1 byte null
- **Checksum:** MD5 is computed over the 7600-byte data block only. On load, the digest is read but not verified; on save, it is recomputed and written.

### Book file

- **Header:** 8 bytes (value 1) + 16 bytes MD5 + 320 bytes of book names (20 names × 16 bytes each, null-padded). Book names are used for display in the UI (e.g. “Book01” … “Book20”).

### FFXI game DATs

- **Location:** Under FFXI install path; exact filenames come from **VTABLE.DAT** and **FTABLE.DAT**.
- **Item DATs:** Fixed record size 0xC00 per item; each logical “item” is read as 0x200 bytes then decoded with `DecodeBlock(..., 5)`. The decoded 512-byte block is parsed as:
  - **itemHeaderFormat:** 14 bytes (ID, Flags, StackSize, Type, ResourceID, ValidTargets).
  - Type-specific skip (e.g. 2–34 bytes depending on item type).
  - UInt32 `num_strings`, then per-string: offset, flags, and string data (with 28-byte offset base for text). String count can exceed 9 (code resizes/clamps and guards against out-of-range and end-of-stream).
- **Other DATs:** Jobs, area, ability, spell, key item, and AT phrase files use other internal formats (e.g. `d_msgFile`, `atphraseFileFormat`); see ATPhraseLoader.cs for readers.

---

## 6. FFXI DAT loading and Auto-Translate

- **Order of operations:**
  1. `GetRegistryKey()` → FFXI install path.
  2. `LoadFileIDs(path)` → fill `_fileNumberArrayList` from VTABLE/FTABLE and `_fileNumberArray` indices.
  3. Per-language and per-type loads: `LoadItemInfo(language)`, `LoadKeyItemInfo`, `LoadJobInfo`, `LoadAreaInfo`, `LoadAbilityInfo`, `LoadSpellInfo`, `LoadATPhraseInfo`, etc., each reading the appropriate DAT(s) and populating internal arrays (`_ATKeys_Items`, `_ATPhrases`, etc.).
- **Languages:** `ffxiLanguages`: LANG_JAPANESE=1, LANG_ENGLISH=2, LANG_DEUTSCH=3, LANG_FRENCH=4. NUM_LANG_MAX=4.
- **File types (ffxiFileTypes):** ITEMS, OBJS, WPNS, ARMR, PUPP, GIL, JOBS, AREA, ABIL, SPEL, KEY, AT_P.
- **GetPhrases:** Filters and returns `FFXIATPhrase[]` by string resource, language, group, message ID, or by search string. Used by the main form for TAB completion and context menus.

---

## 7. Settings and preferences

- **Preferences (static):** In-memory defaults and runtime state (e.g. `Language`, `LoadItems`, `LoadKeyItems`, `LoadAutoTranslatePhrases`, `PathToOpen`, `ShowFileChanged` color). Some values are loaded from Settings on startup and saved back when the user clicks OK in Options.
- **Settings (instance):** `MainForm.settings` loads/saves XML at `Documents\FFXI ME!\settings.xml`. Uses XPath-style keys under a main “settings” node; types supported via `GetSetting(string, string)`, `GetSetting(string, int)`, `GetSettingLanguage`, `GetSetting(string, bool)`, and corresponding `PutSetting` overloads.
- **Options dialog:** Reads/writes Preferences and Settings; user can set language, DAT load toggles, UI options, paths, etc.

---

## 8. Build and maintenance

- **IDE:** Open `FFXI_ME_v2\FFXI_ME_v2.sln` in Visual Studio. Build with Build → Build Solution (e.g. Release | Any CPU).
- **Command line:** From Developer Command Prompt:  
  `msbuild FFXI_ME_v2.sln /p:Configuration=Release /p:Platform="Any CPU"`.
- **Signing:** Both projects reference `.snk` key files that are not in the repo. If the build fails on missing key files, disable assembly signing in both `.csproj` files or add your own key files.
- **.NET 2.0:** The solution targets .NET 2.0; it runs on modern Windows with the included .NET Framework. No SDK-style or multi-targeting is used.

---

## 9. Known compatibility fixes

These changes were made to support current game DATs and avoid runtime errors:

- **IndexOutOfRangeException in itemFormat:** Item DATs can contain more than 9 string entries per item. The `ItemTexts` array is now resized (capped at 32) when `num_strings` exceeds the initial size; assignments are guarded so only in-range indices are written; logtext selection uses bounds and null checks.
- **EndOfStreamException in itemFormat:** Truncated or layout-changed item blocks can leave insufficient bytes for `ReadUInt32` or string data. Added:
  - Stream-length checks before reading `num_strings` and before each offset/flags read in the string loop.
  - Skip of string processing when `data_pos + offset + 28` is past the stream.
  - Inner string-read loop checks for at least 4 bytes remaining before reading.
  - `LoadItemFile` wraps the `itemFormat` constructor in try/catch for `EndOfStreamException` and skips the offending item so the rest of the file can load.

When adding new DAT parsing or changing layout assumptions, add similar bounds checks and consider catching `EndOfStreamException` at a higher level to skip bad records instead of crashing.
