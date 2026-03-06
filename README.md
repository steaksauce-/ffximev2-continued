# FFXI ME! v2 (FFXI Macro Editor)

**Yekyaa's FFXI ME!** is an offline macro editor for *FINAL FANTASY XI* (FFXI). It edits the game's binary macro files (e.g. `mcr1.dat`, `mcr2.dat`) with a graphical UI, TAB-completion for Auto-Translate phrases, and support for FFXI’s in-game character encoding (including Japanese).

- **Original author:** Yekyaa (Chris Baggett), 2005–2014  
- **Status:** Previously abandoned (last update 2014); this repository continues maintenance and compatibility fixes.

---

## Features

- Edit macro sets (Ctrl-1 through Alt-0) for characters and macro books
- Insert **Auto-Translate** phrases with TAB-completion (items, spells, abilities, areas, jobs, key items, etc.)
- **FFXI character encoding**: view/edit text in the game’s encoding; Japanese and other supported languages
- Tree view of characters → books → macro files
- Open by folder or by file; supports the standard FFXI USER directory layout
- Options: language (JP/EN/DE/FR), load items/key items/AT phrases, UI behavior, paths

---

## Requirements

- **OS:** Windows
- **.NET Framework:** 2.0 or later (included on modern Windows)
- **FFXI installation:** Required if you want to load Auto-Translate data (items, spells, etc.). The editor finds the install path via the PlayOnline registry keys.

---

## Build

### Prerequisites

- Visual Studio (e.g. 2019/2022) with **.NET desktop development**, or
- .NET Framework 2.0 targeting + MSBuild

### Steps

1. Open the solution:
   ```
   FFXI_ME_v2\FFXI_ME_v2.sln
   ```
2. Build in Visual Studio (**Build → Build Solution**), or from a **Developer Command Prompt**:
   ```bat
   cd FFXI_ME_v2
   msbuild FFXI_ME_v2.sln /p:Configuration=Release /p:Platform="Any CPU"
   ```

Output:

- **Main app:** `FFXI_ME_v2\FFXI_ME\bin\Release\FFXI_ME_v2.exe`
- **Encoding library:** `FFXI_ME_v2\Yekyaa.FFXIEncoding\bin\Release\Yekyaa.FFXIEncoding.dll`  
  A post-build step copies the EXE to the solution directory: `FFXI_ME_v2\FFXI_ME_v2.exe`.

### Assembly signing (optional)

The projects reference strong-name key files (`yekyaa.pfx.snk`, `yekyaa_ffxi_me.snk`) that are not in the repository. If the build fails with a missing key file, either add valid `.snk` files or disable signing in both `.csproj` files (remove `SignAssembly` and `AssemblyOriginatorKeyFile`).

---

## Run

1. Run `FFXI_ME_v2.exe` (from the solution folder or from `FFXI_ME\bin\Release\`).
2. On first run, if the FFXI path is not found in the registry, you may be prompted to choose the FFXI install directory (e.g. `C:\Program Files\PlayOnline\SquareEnix\FINAL FANTASY XI\`).
3. Open a **folder** containing your USER data (e.g. the folder that contains `mcr1.dat`, `mcr2.dat`, etc.) or a specific macro file.

---

## File locations

- **Macro files:** Typically under the game’s USER folder, e.g.  
  `…\FINAL FANTASY XI\USER\<SquareEnix ID>\<Character ID>\macros\`  
  Files are named `mcr1.dat` … `mcr20.dat` (and more for additional books).
- **Book names:** Stored in a book file in the same area (e.g. one book file per macro set).
- **App data:** Settings and logs are under the user’s Documents folder:  
  `Documents\FFXI ME!\`  
  - `settings.xml` — program settings  
  - `menu.xml` — menu state  
  - `Logs\` — debug/log output when enabled

---

## Command-line options

| Option | Description |
|--------|-------------|
| `-o`, `-options`, `/o`, `/options` | Show only the Options dialog, then exit. |
| `-debug`, `/debug` | Enable debug logging. |
| `path` or `file` | Open this folder or macro file on startup. |
| `/admin=path_to_xml` | Process an XML file list (admin/batch use). |

---

## Usage tips

- **Back up** your USER folder (or at least the `macros` folder) before editing.
- Use **File → Open** to point at your USER directory or the specific character folder; the tree will list characters, books, and macro files.
- In the macro editor, **TAB** opens Auto-Translate phrase completion.
- Right-click in text fields for special characters and phrase insertion.
- Changes are marked with an asterisk and red color; save before closing or switching files.

---

## Documentation

- **Developer documentation:** [docs/DEVELOPER.md](docs/DEVELOPER.md) — architecture, file formats, key classes, and build/maintenance notes.

---

## License and credits

- **Copyright:** Chris Baggett (Yekyaa), 2005–2014.  
- **Trademarks:** FINAL FANTASY XI and PlayOnline are trademarks of Square Enix. This project is not affiliated with Square Enix.  
- This repository maintains and extends the original codebase (e.g. compatibility with current DAT formats and runtime fixes).
