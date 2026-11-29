# Changelog

## [Unreleased]

### Added

- `unpin install vim` creates `vi`, `ex`, `view`, `vimdiff`, `rvim` and `rview`
  too, the names nixpkgs installs; each starts Vim in its mode (on Windows,
  `vimdiff.exe` did not start diff mode before).

### Changed

- Messages and menus are in English only, on every system. The translations
  never worked on Linux, and on Windows they needed a `gettext` DLL the binary
  does not have. The binary is about 2.9 MB smaller.
- On Windows, Vim is now the **Huge** build, like Linux and macOS: `:terminal`,
  `term_start()`, `job_start()` and channels work (the terminal runs on
  ConPTY), along with the rest of the Huge feature set. It was built as
  **Normal** before, without any of them.

### Fixed

- On Windows, `iconv()` and every character-set conversion that goes through
  it (`'fileencoding'` values such as `latin1`, `koi8-r` or `shift_jis`) did
  nothing: Vim looked for an `iconv.dll` that the binary never had, and
  `has('iconv')` was 0. The conversion library is now built in.

## [9.2.0541-1] - 2026-09-26

### Fixed

- On Windows, the bundled runtime is discoverable again, not merely readable.
  `:packadd matchit` (and the other 15 packages Vim ships) did nothing,
  `:colorscheme <Tab>` offered no names, `:syntax <Tab>` offered no names and
  `readdir()` returned an empty list — every one of those searches a directory,
  and the embedded tree answered only exact file names. Linux and macOS were
  never affected. All four now report exactly what the Linux build reports.
- Runtime directory listings no longer repeat a name. `:e $VIMRUNTIME/<Tab>`
  offered `ftplugin/` and `indent/` twice, and sixteen names in all were
  doubled across the tree.
- `vimtutor.1` is no longer shipped: it documents a shell script this binary
  does not contain. The pages that stay all describe something you can run —
  `xxd`, and the modes `vim -d`, `-e`, `-R`, `-Z` and `-y`.

### Changed

- Updated to Vim 9.2.0541.
- The Linux and macOS binaries are now built by the unpin-llvm engine (clang
  with full LTO) instead of nixpkgs' gcc.
- The Windows binary is now built by the same compiler as the Linux and macOS
  ones. Its size barely moves (15.5 MB to 15.4 MB); `--version`, the embedded
  runtime (reading, `:packadd`, syntax highlighting), writing a file and `xxd`
  were checked under Wine.

  It now uses the Universal C Runtime, which is part of Windows 10 and later.
  On Windows 7 or 8.1 that runtime has to be installed first — it comes through
  Windows Update. The previous binary did not need it.

- One mechanism now connects Vim's file reads to the runtime tree embedded in
  the binary, on every platform. There used to be two, one for Linux and one for
  macOS, and neither survives the move to the new compiler; both were replaced
  by the shared one that does.

  Nothing about the editor changes. On every Linux target the embedded runtime
  reads back exactly as before — `filetype.vim` is still 1675 lines, `syntax/`
  still holds 770 files, `:syntax on` still loads, `xxd` still runs — and the
  Windows binary answers the same on every check it did before.

  The x86_64 binary grew from 15.5 MB to 16.6 MB. That is the new compiler's
  code generation, not a lost optimisation: putting back the dead-code trimming
  the gcc build used recovers 45 KB of the 1.1 MB.
