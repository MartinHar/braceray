# Braceray

<img src="images/icon-128.png" alt="" width="96" align="right">

**X-ray vision for giant JSON.**

Braceray is a free, read-only desktop viewer for Windows and macOS that opens
2 GB+ JSON files instantly and searches them at disk speed. Files are memory-mapped and never
parsed into memory as a whole, so a 2 GB file does not need 20 GB of RAM.

![Braceray with a 2 GB file: tree, raw view, search results](images/screenshot.png)

## Features

- **Open JSON of any size**: file dialog, drag & drop, recent files, `braceray <file>`, and on
  macOS "Open With" / double-click. The first rows show in well under a second, while the full
  index builds in the background (with progress and Cancel).
- **Validation with exact positions**: "Invalid JSON at line 48,133,774, column 1"; browse the
  valid part anyway. Clear messages for empty, binary and UTF-16/32 files.
- **Index cache**: the second open of a big file is instant.
- **Tree view** of the whole document, virtualized (millions of rows scroll at 60 fps); huge
  arrays are grouped `[0 … 999]`; keyboard navigation.
- **Raw view** next to the tree, syntax-highlighted, pretty-printed on the fly for minified
  files, synced with the tree both ways; Go to line, `line:col`, `@offset` or path.
- **Search** at disk speed with an exact match count, a results list with JSON paths, F3 / Shift+F3,
  match case and whole word; regex and keys-only / values-only search.
- **JSONPath queries** (RFC 9535) in the same search field, on the whole file without loading it:
  `$..price`, `$.items[*].email`, `$.items[?@.price > 10]`, with `length`, `count`, `match`,
  `search` and `value`.
- **Breadcrumbs and copy**: path as JSONPath, jq, JavaScript or JSON Pointer; value raw,
  formatted or minified (big values in the background, or export to a file).
- **Bookmarks** on any value (Ctrl/Cmd+B), named, reordered and kept per file across restarts;
  F2 / Shift+F2 step through them. If the file is regenerated, they're found again by their
  path.
- **JSON Lines** (`.ndjson`, `.jsonl`): one record per line, each indexed on its own (a 1 GB log
  in under a second); invalid lines are listed with line and column while the rest stays browsable;
  JSONPath `$` is each record.
- **Table view** (Ctrl/Cmd+4) for arrays of objects and JSON Lines records: columns found from a
  sample, sort by any column (millions of rows in under a second), resize / move / hide columns
  (kept per file), open nested values one level down, copy cells as TSV for spreadsheets.
- **Compare two files** of any size (two 1 GB files in about a second): array elements paired by
  position, by a key such as `id`, or best match; key order and number spelling can be ignored.
  The results list every change with both values, filter chips and F7 / Shift+F7; the selected
  change is shown side by side with the changed part marked. Export the differences as JSON or as
  a JSON Patch (RFC 6902). `braceray --compare a.json b.json` starts one from the command line.
- **Export**: search or JSONPath matches to JSON or JSON Lines (the whole record, the nearest
  object or the value; as in the file, pretty or minified); any array or the table to **CSV**
  (pick and order columns, nested values as JSON text or `customer.email` columns, `,` / `;` /
  tab, BOM for Excel, formula protection). Records kept as in the file are written at over
  2 GB per second; a stopped export leaves no file.
- **Convert to UTF-8**: UTF-16 and UTF-32 files are turned into a UTF-8 copy and opened.
- A calm native look: sidebar with open and recent files, Tree · Split · Raw · Table
  (Ctrl/Cmd+1 / 2 / 3 / 4), dark, light and system themes, six accent colours.

Planned: comparing one file with up to four others, a command-line tool, JSON Schema validation
and type generation (v2.1). Out of scope: editing, cloud features, accounts, telemetry.

## Install

Download the latest release from
[GitHub Releases](https://github.com/MartinHar/braceray/releases/latest). Braceray is a free project,
so its builds are not code-signed; your system asks once before the first launch.

### Windows 10 / 11 (x64)
1. Download `Braceray-<version>-windows-x64.zip` and extract it.
2. Run `Braceray.exe`. No installation is needed.
3. If **SmartScreen** says "Windows protected your PC": click **More info**, then **Run anyway**.

To open `.json` files by double-click: right-click a file → *Open with* → *Choose another app* →
*Look for another app on this PC* → select `Braceray.exe`.

### macOS 11+ (Apple Silicon and Intel)
1. Download `Braceray-<version>-macos-universal.dmg`, open it and drag **Braceray** to
   **Applications**.
2. First launch: if macOS says it can't verify the developer, open *System Settings → Privacy &
   Security*, scroll down and click **Open Anyway**. Or in Terminal:
   `xattr -dr com.apple.quarantine /Applications/Braceray.app`
3. Braceray then appears in Finder's *Open With* menu for `.json` files.

### Linux (x64, unofficial)
`Braceray-<version>-linux-x64.tar.gz` contains the `braceray` binary. It needs the usual
GTK / X11 / Wayland libraries.

For an entry with the icon in the applications menu, run this in the extracted folder:

```sh
install -Dm755 braceray ~/.local/bin/braceray
install -Dm644 braceray.png ~/.local/share/icons/hicolor/256x256/apps/braceray.png
install -Dm644 braceray.desktop ~/.local/share/applications/braceray.desktop
```

Check a download against `SHA256SUMS.txt` from the same release:
`shasum -a 256 <file>` (macOS / Linux) or `Get-FileHash <file>` (PowerShell).

## Keyboard shortcuts

`Mod` is Cmd on macOS and Ctrl on Windows / Linux. Press `?` in the app for the full list.

| Keys | Action |
|---|---|
| `Mod+O` / `Mod+W` | Open file / close the file |
| `Mod+F` | Search |
| `F3` / `Shift+F3`, `Enter` / `Shift+Enter` in the search box | Next / previous match |
| `Mod+Shift+F` | Show / hide the results panel |
| `Mod+L` | Go to line, `line:col`, `@offset` or path (`$.items[3].id`) |
| `Mod+Shift+C` | Copy the path of the selection |
| `Mod+C` | Copy the selected value (tree) or text (raw view) |
| `Mod+1` / `Mod+2` / `Mod+3` / `Mod+4` | Tree · Split · Raw · Table |
| `Mod+0` | Show / hide the sidebar |
| `F7` / `Shift+F7` | Next / previous difference (compare) |
| `↓` in the empty search box | Recent searches |
| `←` `→` `↑` `↓`, `Home` / `End`, `PageUp` / `PageDown`, `Enter`, `*` | Navigate, expand, collapse |
| `Ctrl+Shift+D` | Frame-time overlay |

## Performance

Measured on an Apple M3 Pro (12 cores, 18 GB) with generated 2 GB test files.

| Operation (2 GB file) | Target | Pretty `orders_2g` | Minified `orders_min_2g` |
|---|---|---|---|
| Open → first content | < 1 s | 6.6 ms | 7.9 ms |
| Full index (warm / cold) | < 5 s / < 10 s | 1.08 s / 2.78 s | 1.74 s / 3.48 s |
| Re-open with the index cache | < 1 s | 16 ms | 3.6 ms |
| Plain search, exact count | < 1.5 s | 19 ms | 20 ms |
| Case-insensitive search | < 3 s | 21–49 ms | 21–72 ms |
| Index memory | ≤ 25 % of the file | 21.9 % | 4.2 % |
| Scrolling tree / raw / results | 60 fps | frames < 16 ms | frames < 16 ms |

## How Braceray compares

Other desktop viewers for large JSON files, as described on their own websites and READMEs
(checked 2026-11-29). Their size and memory figures are their own claims, not our measurements.
**✅** yes · **❌** no (they say so) · **🔜** planned · **–** not stated on their pages.

| | **Braceray** | [Dadroit](https://dadroit.com/) | [bigJson](https://github.com/hi-malay/bigjson) | [BigJSON](https://github.com/bandusix/huge-json-viewer) (bandusix) | [Pandia](https://github.com/hendurhance/pandia) |
|---|---|---|---|---|---|
| Price | Free | Free for non-commercial use; $98 / yr (Standard), $198 / yr (Advanced) | Free | Free | Free |
| License | Freeware (free to use) | Proprietary | MIT | MIT | Apache-2.0 |
| Windows / macOS / Linux | ✅ / ✅ / unofficial | ✅ / ✅ / ✅ | ✅ / ✅ / ✅ | ✅ / ✅ / – | ✅ / ✅ / ✅ |
| Largest file (stated) | No fixed limit; tested with 2 GB | 50 MB free, 2 GB Standard, 1 TB Advanced | ~3 GB with 16 GB RAM; files larger than RAM "not yet" | 4 GB | 10 GB; editing / validation / compare up to 200 MB |
| Memory (stated) | File memory-mapped; index 4–22 % of file size | About 1 × file size | Close to the file size | 1.5–2 × file size | Files up to 2 GB read into memory; larger files memory-mapped |
| Tree view | ✅ | ✅ | ✅ | ✅ | ✅ |
| Raw text view | ✅ | – | ❌ (not yet) | – | ✅ (code view) |
| Table / grid view | ✅ | – | – | – | ✅ |
| Text search (keys and values) | ✅ | ✅ | ✅ | ✅ | ✅ |
| Regex search | ✅ | ✅ | – | ✅ | – |
| JSONPath queries | ✅ | – | ✅ | – | – |
| NDJSON / JSON Lines | ✅ | ✅ | – | ✅ | – |
| Export to CSV | ✅ | ✅ | – | ✅ | – |
| Diff two files | ✅ (no size limit; tested with 2 × 1 GB) | – | ❌ (not yet) | – | ✅ (up to 200 MB) |
| Editing | ❌ (read-only by design) | – | ❌ | ❌ | ✅ (up to 200 MB) |
| Index cache (instant re-open) | ✅ | – | – | – | – |
| Invalid JSON: exact line / column | ✅ | – | – | – | – |
| Network use | None | – | None | Anonymous usage stats (opt-out) | Daily update check |

Product names are trademarks of their owners and are used only to identify them. Spotted
something wrong or out of date? Please [open an issue](https://github.com/MartinHar/braceray/issues)
and we'll fix it.

## Privacy

Braceray never sends your data anywhere: no telemetry, no accounts, no network access. Files are
opened read-only and never modified. The index cache and settings stay on your machine (see
*Where the app keeps its files* below). If the app crashes, it writes a local log and offers to open
a prefilled GitHub issue in your browser; nothing is sent automatically.

### Where the app keeps its files
- Settings and recent files: `~/Library/Application Support/io.github.martinhar.braceray/settings.json`
  (macOS), `%APPDATA%\martinhar\braceray\config\settings.json` (Windows),
  `~/.config/braceray/settings.json` (Linux).
- Index cache: `~/Library/Caches/io.github.martinhar.braceray/index` (macOS),
  `%LOCALAPPDATA%\martinhar\braceray\cache\index` (Windows), `~/.cache/braceray/index` (Linux).

## Problems and ideas

Please [open an issue](https://github.com/MartinHar/braceray/issues/new/choose). For a crash, the
app's crash dialog fills in the details for you. Security problems: see [SECURITY.md](SECURITY.md).

## License

Braceray is **freeware**: free to use on any number of computers, for personal and commercial
purposes. Modifying, reverse engineering and reselling it are not allowed; the source code is
not published. The full terms are in [LICENSE](LICENSE); the open-source components it is built
with and their licenses are in [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md) (also in the
app: *? → About Braceray → Third-party licenses*).
