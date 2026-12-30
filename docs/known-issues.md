# Known Pitfalls and Historical Bugs

Record of traps encountered during development and their workarounds. Prevention against hitting the same issue again.

## 7-Zip Format CLSID

Format CLSID passed to 7z.dll's `CreateObject` is identified by byte `XX` in `{23170F69-40C1-278A-1000-00011000XX0000}`. **This `XX` value can differ from SDK documentation and old sample code.**

Measured values (verified with 7-Zip 26.00 ZS, enumerated via `GetNumberOfFormats` / `GetHandlerProperty2`):

| Name | byte | Extensions |
|---|---|---|
| 7z   | `0x07` | 7z |
| Zip  | `0x01` | zip jar ... |
| BZip2 | `0x02` | bz2 |
| Tar  | `0xEE` | tar |
| GZip | `0xEF` | gz |
| Xz   | `0x0C` | xz |
| Cab  | `0x08` | cab |
| Iso  | `0xE7` | iso |
| Rar  | `0x03` | rar (RAR 1.5–4.x) |
| **Rar5** | **`0xCC`** | rar (RAR 5+) |
| Arj  | `0x04` | arj |

**Warning:** Old sources sometimes list Rar5 byte as `0x04`, but this is **incorrect**. `0x04` is Arj. Implementing `Rar5 = 0x04` causes `CreateObject` to return Arj handler, which doesn't recognize RAR files and returns `S_FALSE`, resulting in a hard-to-debug bug.

When using a different DLL build, enumerate and verify with `GetNumberOfFormats` and `GetHandlerProperty2` at startup for safety.

## IInArchive::Open Return Values

`archive->Open()` returns `S_FALSE` on format mismatch. Since `FAILED(S_FALSE) == false`, error checking must test both `FAILED(hr) || hr == S_FALSE`. Conversion to `E_FAIL` is caller's responsibility.

## PROPVARIANT Integer Width Varies by Format (entry size shows 0)

`IInArchive::GetProperty` returns integer properties (`kpidSize`, `kpidPackSize`, …)
with a width that depends on the **format handler**, not a fixed type:

- 7z / Zip / most modern formats → `VT_UI8` (64-bit, read via `prop.uhVal.QuadPart`)
- **CAB and other 32-bit formats → `VT_UI4`** (32-bit, read via `prop.ulVal`)

A strict `if (prop.vt == VT_UI8)` check therefore **silently drops CAB sizes**, and the
file list shows size 0 even though `7z.exe l` reports the correct size. Always coerce the
PROPVARIANT through a width-agnostic helper (`PropToUInt64()` in `SevenZip.cpp`) that
handles `VT_UI8`/`VT_UI4`/`VT_UI2`/`VT_UI1` (and signed variants).

Note this is distinct from the **packed (compressed) size of a solid CAB block**, which is
genuinely absent per file: CAB compresses multiple files into one LZX block, so 7z.dll
returns `kpidPackSize` as `VT_EMPTY` → 0 for each entry (only the archive total is
meaningful). `7z.exe l` likewise leaves the per-file "Compressed" column blank. That 0 is
correct 7z.dll behavior, not a bug.

## RAR4 / RAR5 Routing (7z.dll RAR handler)

RAR **reading** (list/extract/test) is handled by 7z.dll's RAR handler; only RAR **writing**
(compress/delete) is delegated to B2E. RAR4 / RAR5 cannot be distinguished by `.rar` extension
alone (magic bytes required). `SevenZip::OpenArchive` tries the RAR5 handler (CLSID byte `0xCC`)
and falls back to RAR4 (`0x03`). Fall back not only when `archive->Open` returns `S_FALSE`, but
also on `FAILED(hr)`.

## COutFileStream Requires IOutStream

Writing 7z archives requires **seekable** `IOutStream` to rewrite headers later. Implementing `ISequentialOutStream` alone produces empty archives. Must also implement `IOutStream::Seek` and `SetSize`. After `SetSize` is called, restore file pointer to original position (otherwise subsequent Writes corrupt data).

## Extract Callback Return Values Abort Everything (2026-12)

In `IArchiveExtractCallback` methods (`GetStream`, `SetOperationResult`, …), **any return value
other than `S_OK` — including `S_FALSE` — aborts the whole `IInArchive::Extract` call**: the 7z
handlers wrap each callback in `RINOK`, which bails on `!= S_OK`, not on `FAILED()`. Because
`S_FALSE` still passes `SUCCEEDED()`, the operation then *looks* successful while every later
entry is silently dropped.

To skip one entry, return `S_OK` with `*outStream = nullptr`, count the failure in the callback,
and turn it into an error after `Extract` returns (`CExtractCallback::Failures()` /
`FirstError()`, checked in `SevenZip::Extract`).

Trigger seen in practice: a tar created on Linux with entries like
`dwh_common.conf.202441.2025-02-03@19:43:35~`. `:` is invalid in Win32 names (NTFS parses it as an
alternate-data-stream separator), so `CreateFileW` failed and extraction stopped at that entry.
Entry paths are therefore sanitized like 7-Zip does (`MakeWindowsSafeRelPath`): `: * ? " < > |`
and control chars → `_`, trailing dots/spaces → `_`, reserved device names (`CON`, `NUL`,
`COM1`…) get a `_` prefix. `.` / `..` components are left intact so the Zip Slip guard in
`ResolveWithinDest` still rejects them.

## Damaged Data Is Reported Only via SetOperationResult (2026-12)

`IInArchive::Extract` returns `S_OK` even when entries fail CRC, contain bad data or are truncated.
The only signal is the `opRes` argument of `SetOperationResult`. Ignoring it made extraction of
corrupt archives look successful. Every extract callback must convert it (`OperationResultToHr`)
and the caller must check it after `Extract` returns. `kDataAfterEnd` is deliberately not an error.

Damaged `.tar.xz`-style files are not auto-unwrapped; they are listed as a single `.tar` entry.
Unwrapping would leave later Extract/Test calls looking only at the temp `.tar`, hiding the damage.

## Stream Formats Without a Stored Name (.xz, .bz2, ...) (2026-12)

Formats such as xz and bz2 store no filename, so `kpidPath` is empty for their single entry.
`OpenArchive` synthesized a name for the listing, but `CExtractCallback` re-reads `kpidPath` from
the DLL and got an empty path, so the output path resolved to the destination directory itself and
file creation failed. `.tar.xz` and most `.gz` files hid the bug (tar unwrap / stored name).

Both paths now use `SynthesizeStreamItemName()` (`SevenZipRead.cpp`), so the extracted file gets the
listed name. Any fix-up applied to listed entry names must also be applied on extraction.

## RAR Compression Routing (B2E)

7z.dll cannot write RAR, so RAR **compression/deletion** is delegated to B2E: `B2e_Compress` /
`B2e_Delete` run the `rar.b2e` script, which invokes WinRAR / Rar.exe. All RAR write entry points
(`App::RunCompressMode` from the CLI, the Add/drag-drop flow, and `B2eBackend`) funnel through the
same `B2e_*` functions, so there is a single RAR write path. Note `SevenZip::FormatToOutGuid("rar")`
is intentionally unsupported (it would fall back to the 7z handler), which is why RAR writing must
never reach the 7z.dll path. The legacy `unrar.dll` / `rar.exe` / `RarProcess` backend has been
removed; do not reintroduce its struct-packing or path-separator workarounds.

## Manifest Embedding

CMakeLists.txt specifies `target_link_options(Aile PRIVATE "/MANIFEST:NO")` to suppress linker auto-generation. Manifest embedded from `res/Aile.rc` via `1 RT_MANIFEST "manifest.xml"`. Both would cause duplicate resource error.

## DPI Support

Manifest's `dpiAwareness = PerMonitorV2` alone OK for Windows 10+. For older Windows, dynamically call `SetProcessDpiAwarenessContext` with `GetProcAddress` at start of `wWinMain`. Double declaration with manifest is harmless (manifest takes priority).

## `WM_INITMENUPOPUP` System Menu Exclusion

`WM_INITMENUPOPUP` fires not only on menu bar popups, but also on **system menus like title bar right-click**. `HIWORD(lParam) != 0` is the system menu flag, so must exclude with `if (HIWORD(lp) == 0) OnInitMenuPopup(...)`. Otherwise, `EnableMenuItem(ID_DELETE, ...)` etc. get called on system menu causing nonsensical state (harmless in practice but passes unfound IDs repeatedly with `MF_BYCOMMAND`).

## Menu Label `&` Escaping

In `AppendMenuW` strings, `&` **underlines (accelerator) the next character**. When **dynamically inserting file paths in menus** (e.g., MRU), paths with `&` (example: `C:\Tools\AT&T\foo.7z`) appear corrupted if treated literally as accelerators. Must escape `&` to `&&`.

## `ProgressPostSink` Throttling

7z.dll callbacks invoke progress very frequently. Calling `PostMessage(WM_APP_PROGRESS, ...)` per callback overflows message queue, **canceling cancel button click is delayed/discarded, making cancellation appear impossible**. Must check `GetTickCount` in `ProgressPostSink::OnProgress` to **throttle to ~20Hz** (filter via `m_lastPostTick`).

## `IsDialogMessageW` Limited to VK_TAB Only

Calling `IsDialogMessageW(hwnd, &msg)` on all `WM_KEYDOWN` in message loop consumes `WM_SYSKEYDOWN` internally, **disabling menu mnemonics like Alt+F** (becomes two-step: Alt alone, then F). Restrict to tab navigation only: `if (msg.message == WM_KEYDOWN && msg.wParam == VK_TAB)`.

## Backend Cancel vs. Failure Disambiguation

Backends whose native API collapses the result to a bool (e.g. an external tool's exit code)
make user **cancellation indistinguishable from failure**. After such an operation, check
`sink->IsCancelled()` and normalize to an `E_ABORT` equivalent so the error dialog is suppressed
on a deliberate cancel. (This applied to the removed unrar.dll test path and applies equally to
B2E external-tool operations today.)

## `ForceForeground` (Foreground Theft)

When parent process already exited (e.g., launcher-spawned), `SetForegroundWindow` alone gets demoted by Windows focus restriction. Two-step: `AttachThreadInput(myTid, fgTid, TRUE)` to attach foreground app's thread, momentarily add `HWND_TOPMOST` to push Z-order, then call `SetForegroundWindow` (`ForceForeground` namespace function in `MainWindow.cpp`).

## B2E External-Tool Cancel Path

Cancelling a B2E operation forcibly terminates the spawned external tool (`TerminateProcess`),
but this only works if the progress dialog invokes its cancel callback even for operations that
emit no progress messages. `ProgressDlg::RunMessageLoop()` must therefore check the sink's
cancelled state after dispatching **any** UI message, not only after `WM_APP_PROGRESS`. Otherwise
B2E-driven compression (e.g. WinRAR GUI) appears uncancellable. (Note: B2E *delete* cancellation
is currently not wired — see `docs/specification.md` limitations.)

## Self-Extracting (SFX) Module Location

7z SFX is simple: read `7z.sfx` (GUI) or `7zCon.sfx` (console) from **same directory as `7z.dll`**, then prepend to compressed .7z data. SDK doesn't include SFX modules; they come with standard 7-Zip install (e.g., Files\7-Zip). Search by deriving parent dir from DLL full path obtained via `SevenZip::GetLoadedPath()` (`Resolve7zSfxModulePath` in `CompressHelper.cpp`).

B2E formats produce SFX through the script's `sfx:` / `sfxd:` block (executed by `B2e_Compress`), if the script defines one. There is no longer a direct `rar.exe -sfx` path in Aile.

Notes:
- When combining split volumes and SFX, prepend SFX module only to **volume 1** (`.001`); volumes 2+ are normal. `CMultiVolOutStream::FinalizeWithSfx` handles this difference.
- Mixing 7z SFX console/GUI changes runtime behavior but doesn't affect build/extraction (both are valid PE stubs).
- If SFX module detection fails, abort with error without creating `.7z` / `.rar` (`Resolve*SfxModulePath` returns empty string → caller displays `MessageBox`). Do not implement fallback to "just create normal .7z" (confuses users).

## 7z.dll Split Writing is Host Responsibility

7z.dll format handlers (`7zHandlerOut.cpp` etc.) simply **write directly to stream** passed to `UpdateItems(outStream, ...)`. Split logic (switch to next file every N MB) **not in DLL**. `IArchiveUpdateCallback2::GetVolumeSize/GetVolumeStream` interface exists, but it's called by 7-Zip CLI / 7zFM's **self-implemented split stream** (`COutMultiVolStream`), not by handler.

So Aile also self-implements `CMultiVolOutStream` (`SevenZip.cpp`) for split writing, passing it as `IOutStream` to `UpdateItems`. 7z.dll sees single seekable stream.

Notes:
- `IOutStream::Seek` requires **global offset** ⇄ (volIdx, volOffset) mapping (7z.dll frequently seeks near start for header writing)
- `IOutStream::SetSize` called with final archive size, so truncate boundary volume and delete after
- Keep HANDLE for each volume (Seek may return to past volumes)

## Split Archive Reading is Split Handler + `IArchiveOpenVolumeCallback`

Opening `archive.7z.001`, 7z.dll **selects Split handler from extension map**. Split handler requests `archive.7z.002`, `.003`, ... from host via `IArchiveOpenVolumeCallback::GetStream`, builds concatenated stream internally, then passes to actual handler (e.g., 7z). `COpenVolumeCallback` (`SevenZip.cpp`) simply opens matching file from same dir and returns it. If requested file doesn't exist, return `S_FALSE` (DLL treats as final volume signal).

Volume 1 detection in `OpenArchive`: if extension is **all digits** (`001`, `002` etc.), treat as split archive and pass volume callback. RAR's `.partN.rar` has `.rar` extension, so the 7z.dll RAR handler resolves the next volume internally (callback unnecessary).

## RAR 4 CJK Filename Encoding Limitation

RAR 4 archives store filenames in a local code page; the RAR handler converts them to UTF-16 on
read. RAR 5 uses full Unicode. WinRAR 5.0+ no longer creates RAR 4 archives, so legacy RAR 4
files with CJK filenames may still garble depending on the handler's code-page conversion, which
is beyond Aile's control. Workaround: convert to RAR 5 or 7z format.

## 2026-05 Audit Follow-up

- **Archive auto-routing must use path-aware detection.** Startup and drag-drop routing should treat split volume 1 names such as `archive.7z.001` as archives by checking both the trailing numeric extension and the preceding archive extension.
- **Mixed archive + regular input must stay in compress mode.** The specification prefers compression when both kinds are present; startup and drag-drop should not browse the first archive in that case.
- **Do not reuse cached item lists for auto-unwrapped temporary archives.** Wrapper formats such as `.tar.gz` may reopen an extracted temp `.tar`; caching the outer path without preserving that temp path causes later operations to target the wrong file and lose read-only state.
- **Reuse the opened archive password for metadata commands.** Archive properties and archive comment retrieval should use the same stored password as extract/test once the user has already opened an encrypted archive successfully.
- **RAR archive comment writing is not currently supported.** The bundled `rar.b2e` exposes only
  compress/delete (no `comment:` section), and 7z.dll does not write RAR comments. If RAR comment
  editing is added later (via a B2E `comment:` block), treat it as version/charset-sensitive until
  verified against real RAR4/RAR5 comment samples.

## Writable-Format Detection Must Use CLSID, Not the Primary-Extension String

`FormatRegistry::GetWritableFormats()` lists only **one** extension per format handler (the first
token of 7z.dll's `kExtension` string, e.g. `"zip"`). But a handler often covers many alias
extensions (zip also covers `jar`, `z01`, `zipx`, `docx`, `xlsx`, `odt`, `epub`, ...). Comparing an
opened archive's extension against that primary-extension list with `_wcsicmp` (as
`SevenZipBackend::Open` used to) wrongly reports `.jar`/`.docx`/etc. as read-only even though the
underlying zip handler fully supports Add/Delete — 7z.dll's own `DeleteItems` succeeds on them
when called directly.

Fix: resolve the extension to a CLSID via the existing alias-aware `m_extToClsid` map (already used
by `InGuidForPath` for opening) and check that CLSID against the writable-handler set. See
`FormatRegistry::IsWritableExt`. Genuinely non-writable formats (verified via `kUpdate=false`, e.g.
Cab/Iso in the bundled 7-Zip ZS build) are unaffected — this only fixes the alias-extension case.

## Content-Signature Fallback for Misleading Extensions

7z.dll picks the format handler purely from the file's extension (`FormatToInGuid`) and has no
built-in fallback: if that handler's `Open()` fails, the DLL does not try any other format. Unlike
7-Zip/WinRAR (which determine format from the file's content signature, using the extension only as
an ordering hint), Aile without this fallback would treat e.g. a `.zip` renamed to `.7z` as an open
failure — and since open failure and "needs a password" are indistinguishable at that layer, the
caller (`ArchiveOpener::Open`) would assume the header is encrypted and show a password prompt
instead of just opening it.

`FormatRegistry::DetectFormatBySignature` reads the format handlers' own
`kSignature`/`kMultiSignature`/`kSignatureOffset` properties (the same magic-byte tables 7-Zip
itself uses) and matches them against the file's header bytes.
`SevenZip::OpenArchiveWithFallback` tries this as a last resort, after the extension-implied CLSID
and the RAR5→RAR4 pair fail. **Safety invariant:** the retry is skipped whenever the detected format
is the same CLSID already tried (e.g. a header-encrypted `.7z` with a wrong/missing password still
has a valid 7z signature) — this is what keeps the fallback from ever interfering with the
assume-encrypted/password-prompt path. Do not change this to a broader "always try the detected
format" rule without re-verifying the password-prompt flow still triggers correctly.

## MSVC LTO Miscompile on Release Builds (2026-07) — MISDIAGNOSIS, LTO re-enabled

**Correction (2026-07-03):** this was not an LTO miscompile. The real cause was the ninja
header-dependency poisoning documented in the next section: the Release build dir was linking
stale objects with an outdated class layout. The evidence recorded below fits that cause exactly —
"only in a full CMake Release build" (the poisoned incremental dir), while per-file compiles and
the ASan build (both fresh, consistent compiles) worked. After fixing the root cause, a clean LTO
build passed the exact repro (postgresql-42.5.0.jar, 5 consecutive `t`-mode runs, plus other real
jars), and LTO was re-enabled in `CMakeLists.txt`. The original (incorrect) analysis is kept below
for the record.

A full CMake Release build (`/GL` + `/LTCG`, combined with `/GR-` and `/guard:cf`) crashed
(`0xC0000005`) opening a large real-world zip (postgresql JDBC driver jar, 534 entries) inside
`SevenZip::OpenArchiveWithFallback` / `FormatRegistry`'s signature-collection code. The identical
source compiled per-file (no cross-TU optimization) and an AddressSanitizer build both opened the
same file correctly on every run, and manual review found no UB in the affected code — this
narrowed the bug to MSVC's LTO pipeline itself, not application logic. Diagnosed by resolving the
crash address from the Windows Error Reporting `.dmp`/event-log offset against the matching
`Aile.pdb` (`/Zi` + `/DEBUG` are kept in Release for exactly this).

(Superseded) LTO was commented out in `CMakeLists.txt` at the time; per the correction above it
was re-enabled on 2026-07-03 after the true root cause was fixed and the exact repro passed.

**Lesson for future stale-object symptoms:** if Debug works but Release exhibits crashes or wrong
behavior after a header change, check `build_release/CMakeFiles/Aile.dir/**/*.obj` timestamps
against the changed header before suspecting the new code — an incomplete incremental rebuild
(stale `.obj` for a file that transitively includes the changed header) produces an inconsistent
class layout across translation units, which crashes in unrelated-looking code. A clean rebuild of
`build_release` resolves it.

## Ninja Header-Dependency Poisoning via Console Code Page (2026-07)

Root cause of the recurring "incremental Release build produces a crashing binary; clean rebuild
fixes it" pattern (the stale-object lesson above), reproduced deliberately on this machine.

Mechanism: Ninja+MSVC tracks header dependencies by parsing `cl /showIncludes` output against the
`msvc_deps_prefix` recorded in `CMakeFiles/rules.ninja` at configure time. On this machine that
prefix is the Japanese note `メモ: インクルード ファイル:` encoded in **CP932**. `cl.exe` emits
that note in the **console's active code page**, so a build run from a UTF-8 console
(`chcp 65001` — PowerShell 7.4+ can set this on startup) emits UTF-8 bytes that do not match the
CP932 prefix. Ninja then silently stores an **empty-but-valid deps record** (`#deps 0 (VALID)`,
visible via `ninja -t deps`) for every TU compiled in that session. From then on, header changes
never trigger recompiles of those TUs; the stale objects link against freshly compiled ones with
a different class layout, and the binary crashes in unrelated-looking code. A clean rebuild heals
it only until the next mixed-code-page build.

Detection: `ninja -C build_release -t deps | grep -c "#deps 0"` — any non-zero count means
poisoned records. A leaked `メモ: インクルード ファイル:` line in build output (ninja normally
swallows matched lines) is the live symptom of a mismatched build.

Resolution (2026-07-03): the VS **English language pack** was installed and `VSLANG=1033` set as
a user environment variable, then all four build dirs (`build`, `build_release`, `build_x86`,
`build_x86_release`) were regenerated. `msvc_deps_prefix` is now the ASCII
`Note: including file:`, which matches under any console code page — verified by rebuilding under
`chcp 65001` with deps staying intact. The remaining requirement is that **`VSLANG=1033` must be
present in the build environment** (a shell inherited from a pre-2026-07-03 process lacks it; set
it inline). If it is missing, cl emits the Japanese note again and the poisoning returns —
detection: `ninja -t deps | grep -c "#deps 0"`.

In the same pass, all caches were switched from the Strawberry Perl cmake 3.29 / ninja 1.12
(incidental installs, not meant for general use) to the VS-bundled cmake 4.3 / ninja 1.13
(`CMAKE_MAKE_PROGRAM` baked into each cache). Do not build with the Strawberry copies: a
different ninja version discards `.ninja_log`/`.ninja_deps` ("starting over") — measured
consequence is a full rebuild (safe but slow), not corruption.

